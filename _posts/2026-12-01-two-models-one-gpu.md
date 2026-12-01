---
layout: post
title: "Two Models, One GPU"
subtitle: "Why my GPUs sat mostly idle, and how I shared one between two models"
series: "LLM Internals"
date: 2026-12-01
description: >-
  My voice model's GPU showed 28% utilization. It was using about a tenth. What
  utilization actually measures, how to fill one model's GPU first, and how
  hardware slices let two models share one GPU without slowing each other down.
---

For a dubbing demo I ran two small models, each on its own NVIDIA L4. Gemma 4 E4B translates a line of English dialogue into Hindi. OmniVoice speaks the Hindi in a designed voice.

The voice model's GPU showed 28% utilization. I read that as "a quarter used". It was closer to a tenth. I was paying for two whole GPUs and using a small part of each.

So I set out to fill one. The arc:

- What GPU utilization measures, and the number to watch instead.
- Filling one model's GPU before buying another.
- The ways two models can share a GPU, and how a GPU gets cut into slices.
- Deploying two models onto slices of one GPU.
- What each model got, and whether they slowed each other down.
- Adding capacity inside the GPU, and the bottleneck that showed up next.
- Whether it saved money, and when sharing is worth it.

I ran everything on Amazon SageMaker. The L4s were `ml.g6.xlarge` instances. The shared GPU was an NVIDIA RTX PRO 6000 Blackwell (96 GB) in an `ml.g7e.4xlarge`, with an `ml.g7e.2xlarge` for the first two-model runs. Every number here is one I measured. The snippets below are pseudo code, to show the idea without the plumbing.

## What "Utilization" Actually Measures

GPU utilization is the share of time that any GPU kernel was running. One small kernel on a corner of the chip counts as fully busy. It tells you the factory was open, not how many machines were running.

The number that counts the machines is **SM activity**: the share of the GPU's compute units (streaming multiprocessors, or SMs) that had work, averaged over time. NVIDIA's DCGM tool reports it as `DCGM_FI_PROF_SM_ACTIVE`. Here are both numbers for OmniVoice on one L4 as I sent it more work. Each request speaks one short line:

| OmniVoice on one L4 | Requests per minute | Utilization | SM activity | vCPUs in use (of 4) |
|---|---|---|---|---|
| 1 model process, 1 client | 33 | 28% | about 10% | 0.5 |
| 1 model process, 4 clients | 62 | 46% | about 23% | 1.0 |
| 3 model processes, 4 clients | 91 | 100% | 27% | 1.9 |
| 3 model processes, 8 clients | 110 | 100% | 52% | 3.0 |

Utilization hit 100% on the third row and stopped telling me anything. SM activity kept climbing, and even on the last row half the compute units sat idle. From here on, "busy" means SM activity.

## Fill One Model First

The GPU spent most of its time waiting.

One model process handles one request at a time. Between requests, the GPU waits while the process reads the next request and encodes the last one's audio. Even during a request, one line is too little work to keep every compute unit busy: with 4 clients the single process was busy 98% of the time, and SM activity was still 23%.

So I ran more copies of the model on the same GPU, each in its own process, to keep several requests in flight:

```python
# One GPU, three copies of the voice model, each in its own process
workers = [start_process(load_omnivoice, gpu=0) for _ in range(3)]

def handle(request):
    worker = next_idle(workers)          # waits only if all three are busy
    return worker.speak(request.text, voice=request.voice)
```

With the same 4 clients, three processes served 91 requests a minute instead of 62, and the median wait fell from 3.83 to 2.45 seconds. With 8 clients they served 110. At the same hourly price, a minute of speech went from about $0.008 (one request at a time) to $0.0024 (three processes, eight clients).

A language model gets this from its server. vLLM runs all the requests in flight through each step together (I covered how in [Serving the Model](/serving-the-model/)), so eight streams cost barely more GPU time than one. Gemma's log on the shared GPU shows it:

```
Avg generation throughput:  36.4 tokens/s, Running: 1 reqs
Avg generation throughput: 278.6 tokens/s, Running: 8 reqs
```

There's nothing to set up for this. Send requests in parallel, and vLLM batches them.

Filling one model has a ceiling, though. OmniVoice stopped at 52% SM activity, with three of the L4's four vCPUs busy. And a model with little traffic can't fill a GPU however you serve it. The rest of the GPU needs other work, which means another model.

## Four Ways to Share a GPU

Two models can share one GPU in four ways:

- **One process, both models.** Simple when the models share software. These two don't: Gemma runs in vLLM, which claims most of the GPU's memory when it starts, and OmniVoice is its own PyTorch code. One process would tie their library versions, their crashes and their scaling together.
- **Separate processes, taking turns.** This is a GPU's default. Work from different processes can't run at the same time, so the GPU gives each process the whole chip in turn ([NVIDIA](https://docs.nvidia.com/deploy/mps/architecture.html)). It's flexible, since an idle model gives its time away, but a burst on one model delays the other.
- **Separate processes, side by side.** NVIDIA's [Multi-Process Service](https://docs.nvidia.com/deploy/mps/when-to-use-mps.html) (MPS) lets several processes run on the GPU at the same time. They still share its memory bandwidth and cache, and a fatal error in one process is reported to every process on that GPU, which then all have to exit.
- **Hardware slices.** NVIDIA's [Multi-Instance GPU](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/) (MIG) cuts one GPU into slices. Each slice has its own compute units, cache, memory and memory bandwidth.

Taking turns versus slices, in one picture:

```
Taking turns (time-slicing): the whole GPU, one model at a time
  GPU       Gemma | Omni | Omni | Omni | Gemma | Omni | Gemma ...   a burst of voice lines delays translation

Slices (MIG): the GPU cut into four, all running at once
  slice 1   Gemma ..............................................
  slice 2   OmniVoice ..........................................
  slice 3   (free)
  slice 4   (free)
```

Time-slicing is two roommates sharing one kitchen: they take turns, and one person's dinner party delays the other's breakfast. MIG is a duplex: two kitchens, two front doors. The price is flexibility. A slice can't lend its idle compute to a busy neighbour, so every slice needs its own work.

I picked slices. The two models need different software, and in a dubbing pipeline a burst of voice lines must not delay the next translation.

## How a GPU Gets Cut Into Slices

A GPU that supports MIG divides its compute and its memory into equal units. A slice takes some of each, and its name says how many: `1g.24gb` is one compute unit and 24 GB of memory. The RTX PRO 6000 has four of each, so it can become four `1g.24gb` slices, two `2g.48gb`, two small ones beside a large one, or one whole GPU. You pick the cut before the models start, and it can only change while the slices are idle.

Not every GPU can be cut, and each cuts differently ([full table](https://docs.aws.amazon.com/sagemaker/latest/dg/inference-components-accelerator-partitioning.html)):

| GPU | Memory | Slices |
|---|---|---|
| A100 | 40 GB | up to 7 × 5 GB, fewer larger ones, or a mix |
| H100 | 80 GB | up to 7 × 10 GB, 4 × 20 GB, 2 × 40 GB, or a mix |
| RTX PRO 4500 Blackwell | 32 GB | 2 × 16 GB |
| RTX PRO 6000 Blackwell | 96 GB | 4 × 24 GB, 2 × 48 GB, or a mix |
| L4 | 24 GB | can't be sliced |

I used the RTX PRO 6000's quarter: 24 GB, the memory of an L4. Each model keeps the memory it had on its L4, and two quarters are left to grow into.

Inside a container, a slice looks like a smaller GPU. Each model saw only its own slice:

```
nvidia-smi -L   GPU 0: NVIDIA RTX PRO 6000 Blackwell Server Edition | MIG 1g.24gb Device 0
PyTorch         23.6 GiB of memory, 46 SMs        (a whole L4: 22.4 GiB, 58 SMs)
vLLM            Free memory on device (23.34/23.62 GiB)
```

## Deploying Two Models on One GPU

Deploying onto slices comes down to three decisions:

1. **Cut the GPU** once, when the machine starts.
2. **Deploy each model on its own**, with its container image, its weights, and what it needs from the machine: which slice type, how many CPUs, how much RAM.
3. **Name the model in every request.** The machine sends each request to a copy of that model.

The platform puts each copy on a free slice of the type it asked for:

```python
machine = start_machine(gpu="RTX PRO 6000 (96 GB)", vcpus=16, ram_gb=128,
                        slices=["1g.24gb"] * 4)        # four 24 GB slices, fixed from now on

machine.deploy("gemma",
               image="vllm",                           # the stock vLLM container
               weights="s3://models/gemma-4-e4b-it/",
               slice="1g.24gb", cpus=1.5, ram_gb=12)

machine.deploy("omnivoice",
               image="omnivoice",                      # PyTorch, OmniVoice, a small 3-worker server
               weights="s3://models/omnivoice/",
               slice="1g.24gb", cpus=3, ram_gb=8)
```

The machine after those calls:

```
one machine: 16 vCPUs, 128 GiB of RAM, one RTX PRO 6000 cut into four 24 GB slices
┌───────────────┬───────────────┬───────────────┬───────────────┐
│ gemma         │ omnivoice     │ (free)        │ (free)        │
│ vLLM image    │ own image     │               │               │
│ 1.5 vCPU      │ 3 vCPU        │               │               │
└───────────────┴───────────────┴───────────────┴───────────────┘
  call("gemma")   call("omnivoice")
```

On SageMaker, `start_machine` is an endpoint whose config holds the cut (`AcceleratorPartitionLayouts`), and each `deploy` is an inference component that names its slice type (`AcceleratorPartitionType`), CPUs and memory. On a machine you run yourself, `nvidia-smi` creates the slices, and you point each container at one of them.

A slice has to hold the weights, the memory the model works in, and a gigabyte or so for the runtime. For a language model, the working memory is mostly the KV cache: the text it keeps for the requests in flight. Gemma's 14.2 GiB of weights left room for 107,604 tokens of KV cache in a 24 GB slice. OmniVoice's three workers took about 7.2 GiB of theirs.

Each model also brings its own container, which is what made sharing painless. Gemma ran in the stock vLLM container. OmniVoice needed one change. The RTX PRO 6000 is a Blackwell GPU, which CUDA supports from version 12.8, and the PyTorch container I'd used on the L4 was built for CUDA 12.4 without Blackwell kernels. So I rebuilt OmniVoice's image on the newer vLLM container (PyTorch 2.14, CUDA 13), adding OmniVoice and the 150-line server that runs its three workers.

The machine with empty slices was ready in about 2 minutes. Both models were serving about 5 minutes after I deployed them, including pulling two 10 GB images and 16 GB of weights. A model starting again on a machine that already had its image took 42 to 63 seconds.

Calling the models works like calling any model, plus a name. This dubs a scene, all nine lines at once:

```python
def dub_line(line):
    hindi = machine.call("gemma", translate(line.english, fit_in=line.seconds))
    return machine.call("omnivoice", speak(hindi, voice=line.speaker, seconds=line.seconds))

audio = run_all_at_once(dub_line, scene.lines)    # both slices work at the same time
```

The 26-second scene came back translated and spoken in 7.0 seconds:

<p><audio controls preload="metadata" style="width: 100%" src="/assets/two-models-one-gpu-dub.m4a"><a href="/assets/two-models-one-gpu-dub.m4a">Download the Hindi dub</a></audio></p>

The dialogue is from *Tears of Steel* (Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)), translated into Hindi by Gemma and spoken by OmniVoice in designed voices.

Gemma also kept vLLM's OpenAI-compatible API at its own URL on the machine, so a chat-completions client only needed the new address.

## Is a Quarter as Good as a Whole L4?

A quarter has fewer compute units than an L4: 46 against 58. I expected it to be slower. Each test sent requests for about two minutes. A Gemma request translates a nine-line scene, about 305 tokens out. An OmniVoice request speaks one of the four short lines from the L4 tests.

| | Whole L4 | Quarter of an RTX PRO 6000 |
|---|---|---|
| Gemma, 1 stream | 25 tokens/s | **36 tokens/s** |
| Gemma, 8 streams | | 275 tokens/s in total, 35 per stream |
| OmniVoice, 1 request at a time | 33 requests/min | 33.5 requests/min |
| OmniVoice, 3 processes, 8 clients | 110 requests/min | 112 requests/min |

OmniVoice matched the L4. Gemma ran 45% faster on fewer compute units, and the reason is memory. To generate each token, the GPU reads the model's weights from memory, so text generation runs at the speed of memory bandwidth. A slice gets its share of the bandwidth along with its share of the memory. A quarter of the RTX PRO 6000's [1,597 GB/s](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/) is about 400 GB/s; the whole L4 has [300 GB/s](https://www.nvidia.com/en-us/data-center/l4/). (Part of the gap may be the newer vLLM; see Limitations.)

## Do They Slow Each Other Down?

I loaded each model alone, then both at once:

| | Alone | Both busy at once |
|---|---|---|
| Gemma, 8 streams | 34.6 tokens/s per stream | 34.7 tokens/s per stream |
| OmniVoice, 8 clients | 111.6 requests/min | 112.3 requests/min |

No. The medians didn't move either. Gemma's p95, the time 95% of requests finished within, was 9.8 seconds alone and 9.9 to 12.1 seconds in the four runs where OmniVoice was busy too.

## Adding Capacity Inside the GPU

Two models used two of the four slices. I gave the other two to more copies of the busier model:

```python
machine.set_copies("omnivoice", 3)    # each new copy starts on a free slice
```

Each new copy was serving 42 seconds after I asked for it, on a slice the machine already had:

| OmniVoice copies | Clients | Requests/min |
|---|---|---|
| 1 | 8 | 112 |
| 2 | 16 | 228 |
| 3 | 24 | 350 |

Then I loaded every slice at once: Gemma with 8 streams, OmniVoice with 24 clients. Gemma kept 34.8 tokens/s per stream, and OmniVoice served 352 requests a minute. DCGM reports each slice separately, so I could watch all four work in the same minute:

| Slice | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Model | OmniVoice | OmniVoice | Gemma | OmniVoice |
| SM activity | 59% | 61% | 88% | 64% |
| Memory in use | 7.2 GiB | 7.2 GiB | 21.4 GiB | 7.2 GiB |

The misleading number went away on its own: my metrics had no plain utilization for a slice, only SM activity.

That's the whole trip: from one L4 at about 10% to every slice of one GPU at 59 to 88%, serving 272 tokens/s of translation and 24 seconds of speech every second.

The slices also kept changes apart. About one line in 70 had been failing, because OmniVoice sometimes generated silence and then crashed while trimming it. I shipped a fix while both models served traffic, replacing the old copies one at a time:

```python
machine.update("omnivoice", weights="s3://models/omnivoice-v2/", replace=1)    # one copy at a time
```

Over 8 minutes, Gemma answered 306 requests and OmniVoice 172, with no errors from either. A model needs at least two copies for this, so one keeps serving while the other is replaced.

## The New Bottleneck: The CPU

Slices divide the GPU, not the machine. Every model process still needs CPU to unpack requests and package results, and all the slices share one machine's CPUs, memory, disk and network.

I learned this the slow way. To fit more copies, I cut OmniVoice's CPU allowance to half a vCPU, on the theory that it runs on the GPU. With 8 clients it then served 44 requests a minute, and its slice was only 20 to 26% busy. With 3 vCPUs it served 112, and its slice was 64% busy. The GPU had been waiting for the CPU. The allowance is a hard limit, so set it from a load test.

The machine's size mattered too. The `ml.g7e.2xlarge` (8 vCPUs) took only two model copies and refused a third, even one asking for a quarter of a vCPU, while two slices sat empty. The `ml.g7e.4xlarge` (16 vCPUs, same GPU) took all four.

## Did It Save Money?

The bill is per machine-hour, so a fuller GPU only saves money when it means fewer GPUs. Per minute of speech:

| OmniVoice | $/hour | Speech per second | Cost per minute of speech |
|---|---|---|---|
| L4, 1 process, 1 request at a time | 1.13 | 2.4 s | about $0.008 |
| L4, 3 processes, 8 clients | 1.13 | 7.8 s | $0.0024 |
| Quarter of an RTX PRO 6000, every slice busy | 1.25 (a quarter of $5.00) | 8.1 s | $0.0026 |

The biggest saving came from filling one model's GPU: speech more than three times cheaper, on the same hardware. A full slice cost about what a full L4 did. What the shared GPU added was one machine instead of four, walls between the models, a faster slice for the model that needs bandwidth, and spare slices a busy model can take in 42 seconds. For two models alone it costs more: $4.20 an hour for the `ml.g7e.2xlarge` with half its slices empty, against $2.25 for two L4s.

## When to Share a GPU

```
Is the GPU really busy?                    measure SM activity, not utilization
One model with plenty of traffic?          more workers, or a server that batches (vLLM)
Several small models, different code?      hardware slices, one model per slice
Bursty models that rarely peak together?   time-slicing or MPS (I didn't measure these)
A model bigger than a slice?               a bigger slice, or a whole GPU
```

Before you call it cheaper: give every copy its CPUs, keep two copies of anything you'll update, and count the cost per unit of work, not per GPU.

## Limitations

- One day, one machine of each size, and about two minutes per test.
- The L4 runs used older software: vLLM 0.19.1 for Gemma, and PyTorch 2.6 with TorchServe for OmniVoice. The slices ran vLLM 0.34 and PyTorch 2.14. Some of Gemma's 45% may be the newer vLLM.
- Gemma's test sends the same scene every time. vLLM's prefix cache makes the repeated prompt nearly free, so these are mostly generation numbers.
- Round trips include the network from my laptop in India.
- SM activity is sampled once a minute.
- I didn't measure time-slicing or MPS, so I can't say what they would have cost in latency.
- On a fresh 24 GB slice, vLLM's first start ran out of memory while it compiled its kernels. It restarted, and with its compile cache warm it fit. That cost about 45 seconds.
- OmniVoice's weights are licensed CC-BY-NC (non-commercial). The voices are designed from a text description, not cloned from the actors.

## What I Understand Now

I read 28% utilization as a quarter of a GPU. It was a tenth. A GPU is full when its compute units are busy, and utilization can read 100% long before that.

Getting there took three moves: more work per model, more models per GPU, and enough CPU to feed them. Slices made the second move safe. Each model got a GPU its own size, with walls the other couldn't cross, and a new copy started in 42 seconds. The biggest saving still came from the first move, and it needed no new hardware.

Measure the compute units, fill one model, then share what's left.

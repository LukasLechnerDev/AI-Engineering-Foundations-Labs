# Choosing the instance type

We chose Amazon Linux as our operating system. Next, we choose the **instance type**, which
determines the CPU, memory, and networking resources available to our virtual machine.

## What does the name mean?

AWS names instance types using a family and a size. For example, in `t4g.micro`:

| Part | Meaning |
| --- | --- |
| `t` | Burstable performance series, suited to workloads with short bursts of CPU activity |
| `4` | Fourth generation of that series |
| `g` | AWS Graviton processor, using the Arm architecture |
| `.micro` | Instance size, which determines resources such as CPU and memory |

Other series serve different workloads. For example, `c` is compute optimized and `r` is memory
optimized. Our workflow mostly waits for websites and APIs, so a small T-series instance is a
reasonable starting point.

T-series instances use **CPU credits** to burst above their baseline performance. In Unlimited
mode, sustained CPU usage can incur additional charges. This matters more for long, CPU-heavy
workloads than for our occasional job digest.

## CPU and memory

Some examples from the T4g family:

| Instance type | vCPUs | Memory |
| --- | --- | --- |
| `t4g.nano` | 2 | 0.5 GiB |
| `t4g.micro` | 2 | 1 GiB |
| `t4g.small` | 2 | 2 GiB |

A **vCPU** is a virtual CPU available to the instance. How it maps to physical hardware depends
on the processor: on Graviton instances, each vCPU corresponds to a physical CPU core.

**GiB** means gibibyte: 1 GiB is 1,073,741,824 bytes, about 7.4% more than a gigabyte (GB).
For this setup, you can think of 1 GiB as roughly 1 GB of RAM.

We start with `t4g.micro`. If dependency installation or the workflow runs out of memory, move to
`t4g.small` for more RAM. You can change the instance size later, with a stop and restart.

## Match the AMI architecture

Graviton instances require an **Arm64 AMI**. If `t4g.micro` is unavailable in the dropdown, check
the architecture selected under **Application and OS Images**.

This architecture belongs to the remote instance. Your own computer can use Intel, AMD, or Apple
Silicon; that does not prevent you from connecting to an Arm instance through SSH.

## Steps

1. Under **Application and OS Images**, keep Amazon Linux and select **64-bit (Arm)**
2. Under **Instance type**, select `t4g.micro`
3. Check the CPU and memory shown for the selected type
4. Check its availability and Free Tier eligibility for your account and Region
5. Review the displayed On-Demand Linux price before continuing

If your account or Region does not offer that type, `t3.micro` is an x86 alternative. For that
option, select the **64-bit (x86)** Amazon Linux AMI instead. The AMI and instance architectures
must match.

## Costs

The displayed hourly price is for compute. Storage and public IPv4 addresses can add charges.
An idle instance still incurs compute charges while it is running, and a "Free tier eligible"
label does not mean unlimited free usage. Check your remaining credits and account limits.

For a rough monthly compute estimate, multiply the hourly price by 24 and then by 30. Use the
AWS Pricing Calculator for an estimate that also includes storage and other resources.

Next, we create the SSH key pair that lets us log in to the instance.

## More information

- [Instance type naming conventions](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html)
- [General purpose instance specifications](https://docs.aws.amazon.com/ec2/latest/instancetypes/gp.html)
- [Burstable performance instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-performance-instances.html)
- [EC2 Free Tier eligibility](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html)
- [AWS Pricing Calculator](https://calculator.aws/)

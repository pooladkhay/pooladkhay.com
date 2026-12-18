+++
title = "virtualization research on microkernels"
date = 2026-12-17
updated = 2026-12-18
draft = false

[taxonomies]
categories = ["posts"]
tags= ["virtualization", "hypervisor", "microkernel", "redox"]

[extra]
lang = "en"
toc = false
comment = true
code_copy = true
math = false
mermaid = false
outdate_alert = false
outdate_alert_days = 120
display_tags = true
truncate_summary = false
featured = false
+++

What I'm working on, why I think hypervisors on microkernels are still worth studying, and where Redox OS fits in.

<!-- more -->

## How I got here

I want to do systems research on virtualization and hypervisors. So far I've been learning the way I like to learn, by reinventing the wheel: my own experimental hypervisor ([pooladkhay/evmm](https://github.com/pooladkhay/evmm)), and along the way a [small patch to the KVM selftests](@/posts/first-kernel-patch.md).

That got me far enough to understand how a hypervisor like KVM is put together, and to start asking a different question: does it have to be built this way?

## Why it still matters

In one sense, virtualization is old news. Hardware support for it has been around for about twenty years, KVM is mature, and a new VM is one API call away on any cloud.

So why bother?

Well, because what we ask of it keeps growing. Most internet-facing software runs inside VMs, and more and more of what runs in them is code nobody has reviewed: functions uploaded to serverless platforms, CI jobs, and lately code that AI agents write and run on their own. The usual answer for code you can't trust is a throwaway VM per task, which makes the hypervisor the main wall between that code and everything else on the machine.

On a Linux host, that wall is built into Linux. KVM is part of the kernel, so every VM's trusted base includes a full Linux kernel. The userspace half has already been slimming down: [Firecracker](https://firecracker-microvm.github.io/), [Cloud Hypervisor](https://www.cloudhypervisor.org/) and [crosvm](https://crosvm.dev/) are small (compared to [QEMU](https://www.qemu.org/)) VMMs written in Rust, with far fewer emulated devices for a guest to poke at. The kernel half, not so much.

This is where microkernels come in. A microkernel already runs drivers, filesystems and the network stack as ordinary userspace processes, so there's far less kernel underneath a hypervisor to begin with. The natural next question is how much of the hypervisor itself could leave the kernel too, and what that would cost.

The question isn't new. People have been arguing about whether hypervisors are "microkernels done right" for about twenty years [^1], and it hasn't only been talk. In 2010, [NOVA](https://hypervisor.org/) kept a small microhypervisor in the kernel and gave each VM its own userspace VMM, and its authors reported a trusted base at least ten times smaller than existing systems [^2]. NOVA is still around and is the default kernel of Genode's Sculpt OS.

So a small hypervisor on a microkernel isn't the new part. What's changed is the setting: hardware virtualization is everywhere, memory-safe systems languages are practical, and the workloads that need strong isolation are growing fast. If anything, the question matters more now than when that debate started.

## Why Redox

Linux is a great place to learn how virtualization works, but a hard place to try new ideas. KVM is huge, and every design decision in it has years of history behind it.

[Redox](https://www.redox-os.org/) is the opposite. It's a general-purpose microkernel OS written in Rust, and its virtualization story is still largely unwritten. That makes it a good place to ask "what should a hypervisor look like on a microkernel?" and then actually try to answer it.

It's also a different starting point from NOVA, which was designed around virtualization. Redox is a Unix-like OS that has to grow a hypervisor, using the kernel and the interfaces it already has. I want to find out how small that addition can be, and to measure it against KVM.

## Starting as a guest

Before Redox can host virtual machines, it has to be a good guest. That's also the best way to learn what a minimal VMM actually expects from the OS running on it. I wrote about this first step on the Redox blog: [Virtualized Redox: from Virtio-FS to Cloud Hypervisor, and beyond](https://www.redox-os.org/news/virtualized-redox/).

In short:

- A Virtio-FS driver for Redox, so a VM can use directories that live on the host.
- Getting Redox to boot to a shell on Cloud Hypervisor. Unlike QEMU, it doesn't emulate the legacy PC devices Redox was leaning on (the 8259 interrupt controller, the PIT, the HPET), so most of the work was finding every place Redox assumed it was running on an old PC.
- My favorite bug: a `ping -c 4` that only pinged once, because the only thing that woke up sleeping processes was an interrupt from a timer that Cloud Hypervisor doesn't have.
- The remaining work to turn this into a deployable cloud image, and how Redox's capabilities and Virtio-FS fit together for sandboxing.

Both the driver and the Cloud Hypervisor changes are merged.

## What's next

There's more guest-side work to finish first. After that comes the part I'm most excited about, and the reason I got into Redox in the first place: Redox as a host.

The plan, described at the end of the Redox post, splits a hypervisor the Redox way. The kernel owns the VMCB, the nested page tables, the virtual local APIC and the switch between host and guest, exposed through a scheme. Everything else lives in an ordinary userspace VMM process. There's no host code yet, so for now this really is just a plan.

It's the same split as KVM and QEMU on Linux, and that's on purpose: it's a proven layout to start from. What's different is the kernel underneath, which is much smaller when the drivers, filesystems and network stack aren't in it.

But not everything on that list is there for the same reason. The VMCB and the nested page tables have to be in the kernel, because whoever can write to them can reach the host's memory. The virtual local APIC is there for speed: it can live in userspace [^3], but at a cost. How big that cost is on Redox is one of the things I want to measure.

It starts with AMD's SVM, and Intel's VMX comes after that. Which is a bit funny, since my own hypervisor and the selftests patch were both on VMX. I guess it's time to swap Intel's SDM[^4] for AMD's APM[^5]!

Building it is only half of what I'm after, though. The other half is the questions underneath: how little of a hypervisor actually has to live in the kernel, how it should use the microkernel's IPC and schemes, and what all of that costs compared with KVM.

So I'm trying to treat this as research and not just a project. That means working through the papers, and writing down what I expect to see before I measure anything. I'm doing it independently, outside a university or a lab, and (*very much*) still figuring out what that looks like. I'll write more about it here once I have something to show.

I'll also be talking about the guest side at FOSDEM 2027, in the Virtualization and Cloud Infrastructure devroom on Saturday 30 January:<br>[QEMU will dance to anything: a non-Linux guest meets Cloud Hypervisor](https://fosdem.org/2027/schedule/event/fosdem-2027-11373-qemu-will-dance-to-anything-a-non-linux-guest-meets-cloud-hypervisor/).

If you work on hypervisors or microkernels, in academia or industry, I'd love to hear from you, whether it's a paper I should read, a hole in how I'm framing the questions, or an idea for working together. You can find me by [email](mailto:mj@pooladkhay.com) or on [Mastodon](https://discuss.systems/@mjp). And if you're at FOSDEM, come find me after the talk!

My Redox contributions are on the [Redox GitLab](https://gitlab.redox-os.org/pooladkhay/).

[^1]: Hand et al., [Are Virtual Machine Monitors Microkernels Done Right?](https://www.usenix.org/legacy/events/hotos05/final_papers/full_papers/hand/hand_html/index.html) (HotOS 2005).<br>
And the reply by Heiser, Uhlig and LeVasseur, with (almost) the same title: [Are Virtual-Machine Monitors Microkernels Done Right?](https://trustworthy.systems/publications/papers/Heiser_UL_06.abstract) (ACM SIGOPS Operating Systems Review, 2006).

[^2]: Steinberg and Kauer, [NOVA: A Microhypervisor-Based Secure Virtualization Architecture](https://hypervisor.org/eurosys2010.pdf) (EuroSys 2010).

[^3]: KVM still supports a userspace local APIC. QEMU used to offer it (`kernel-irqchip=off`) but removed it in version 8.0. Today's `kernel-irqchip=split` keeps the local APIC in KVM and moves the PIC and I/O APIC out to userspace.

[^4]: Intel's [Software Developer's Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) (SDM).

[^5]: AMD's [AMD64 Architecture Programmer's Manual](https://docs.amd.com/v/u/en-US/40332_4.11_APM_Vol1-5) (APM).

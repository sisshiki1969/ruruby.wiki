## Overview

Ruruby has a simple mark-and-sweep, precise, non-moving garbage collector. Currently, the GC only handles RValue structs which represent objects in Ruby. A RValue struct is stored in a 64-byte slot, and a single heap page (256KB) consists of 64 * 63 slots and a bitmap area (64bit * 63) for marking living objects.

## Allocator

The GC consists of two components: allocator and collector.
The allocator is a mixed type of a so-called bump allocator and a free list allocator, which allocates RValue according to the VM's request. If there are some free slots in the free list, it passes them on, and if there are no free slot, the allocator simply advances the pointer on the current page for allocation.

## Collector

The collector is invoked by VM, and after marking all the objects that can be traced from the root, it collects unmarked objects and connects them to the free list. Since the current GC is non-moving, fragmentation of heap pages occurs as the program executes, but if all objects in a page are 'dead', the entire page is retrieved and prepared for later allocation.
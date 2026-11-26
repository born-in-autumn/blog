---
title: "type system 学习"
date: 2026-10-19
description: "这是一篇笔记的描述。"
---

opaque type（impl Trait）= 一个先保密封的类型

impl sized 直译是"某个实现了 Sized 的类型"

hidden type：被猜出来的类型
defining use： 用到的线索

* opaque type：代码里那个 Secret / impl Sized / Tait。它是信封，对外保密。
* hidden type：编译器推断出来的具体类型，u32 / ()。它是信封里装的东西

opaque 的全部戏码就一句「我知道、你不许知道」。定义方必须兑现承诺：算出的 hidden type 得真是 Iterator。使用方不准依赖 hidden type 的任何细节，不许假设它一定是 Map。两边规矩都焊死，类型系统才安全。


别名的四种形态

Projection	<T as Trait>::Assoc	"去问 T 要，答案取决于选中了哪个 impl"
Inherent	<T>::Assoc	同上，但走固有 impl
Opaque	impl Trait 背后那个类型	编译器合成、源码里没有名字的"神秘类型"
Free	你自己起的名字，如 Ty<'a>	"这个名字有真正的定义，用的时候保留名字，等你需要时再去查"

归一化（normalize）：把 alias 换成它实际等于的东西（选 impl、查定义）。换得动就换；换不动就保持 alias 原样，并贴一张"我看不穿"的便利贴。


Alias(IsRigid::Yes, Opaque) = "我看不穿，别动它"；IsRigid::No = "可以展开/可以定义"。
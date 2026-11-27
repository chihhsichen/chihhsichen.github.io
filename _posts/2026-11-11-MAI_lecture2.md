---
layout:     post
title:      Multimodal Artificial Intelligence Lecture 2
subtitle:   Self-Supervised Learning
date:       2026-11-11 22:46:18 +0800
author:     czx
toc:        true
math:       true
mermaid:    true
catalog:    true
categories: ['Course Notes', 'Multimodal AI (CSIE5412)']
comments:   true
tags:
  - Lecture Note
  - Multimodal AI
---

# CSIE5412 Multimodal AI Lecture 02: Self-Supervised Learning

In this lecture, we will focus on self-supervised learning, which is the fundation of modern transformers, foundation models, etc.

## Learning Types

其实我们已经见过很多 learning 的形式了，我们来用一张图讲一下。

![image-20261111235248611](https://files.seeusercontent.com/2026/11/11/Lvg5/image-20261111235248611.png)

### Supervised Learning

这是最常见的 learning 形式。很显然，有一堆资料 $\{ x_1, ..., x_n \}$ ，我们按照既有的 label 把它们分开。这里，所有的 data 都有对应的 labels 。

### Unsupervised Learning

Unsupervised learning 的任务不同，它的任务是将我们手上的 data 按照一些特征进行分群。比如，可以分成两个很近的群，或者多个群。

### Semi-supervised Learning

在这个任务下，我们有一堆有 label 的资料，也有一堆没有 label 的资料。我们想通过 labeled data 的学习，做到学到的 model 也能 apply 在没有 label 的资料上，从而达成分类的效果。

### Weakly-supervised Learning

这是一个 label quality 不太好的任务。我们受伤可能有标错误 label 的资料，我们期望正确地将它们分类。

### Self-Supervised Learning

这是我们今天想讨论的主题。

首先，我们拿到的 data 本身是没有任何 label 的。在这些资料的基础上，我们会自己去 design 一些任务，这些任务称为 `Pretext Tasks` 。

> 例如，我们可以 define 一个分类的任务，然后这样这些 data 自己就会带上某些 label, 这被称为 Pretext label.

然后我们在自己定义的这些任务上进行学习，从而期望使**把 model train 到一个程度**，从而使得这个 model 在接下来的具体实作任务中会有帮助。

---

我们总结一下：

![image-20261112001616407](https://files.seeusercontent.com/2026/11/11/wvW3/image-20261112001616407.png)

## Why Self-Supervised Learning?

为什么要折磨自己去定义一些所谓的 pretext tasks 呢？大概有两个原因

* Collecting **manual labels** is *expensive* and *hard to scale up*
  * 这在现在的 model training 里是非常常见的，我们不可能搜到很多优质的资料，请人来标注也很困难
* Abundant unlabeled data should not be wasted
  * 当然每笔资料都不能浪费～

![image-20261112002246338](https://files.seeusercontent.com/2026/11/11/Y5qq/image-20261112002246338.png)

因此，我们的解法就来了，在 self-supervised learning 中，

1. Define a **pretext task** based on unlabeled datasets
2. **Automatically generate labels** from the unlabeled data themselves (必须是自动的，不然为什么不直接 supervise learning 呢？)
3. Train on **unsupervised data** with **supervised learning objectives**

做起来大概就是下面这样：

![image-20261112003154209](https://files.seeusercontent.com/2026/11/11/Cuk1/image-20261112003154209.png)

train 完之后，中间的 model 就被做到了一个程度，理想情况下就要比没 train 的好。 

### SSL v.s. Supervised Learning

在我们熟悉的 Supervised Learning 里，大概有

* Labeled Data are ethnic. 这些资料是真实的
* 一般来说，这个 labeled dataset 不会太大，不然我们直接在那个大的 dataset 上启动任务就好了
* 在这个 SSL $\rightarrow$ Supervised Learning 的架构来说，Supervised learning 的作用还是在解决我们关心的 downstream task 上

![image-20261124235312876](https://files.seeusercontent.com/2026/11/24/i3Yj/image-20261124235312876.png)

## How Self-Supervised Learning?

怎么做 SSL 同样是一个问题。之前提到的所谓 Pretext Task到底是什么呢？

> Pretext Task: To predict a subset of information from the rest. In this settings, both inputs and labels have been provided by the data **itself**.

这是设计 Pretext Task 的一个重要方式，也就是说，我们通常情况下应该通过 data 本身具有的特性去做 task 的设计。我们来看一个经典的 talk 的例子：

![image-20261124235557800](https://files.seeusercontent.com/2026/11/24/w5Zq/image-20261124235557800.png)

可以发现主要还是有四个设计的维度。关键的点是

1. Predict any part of the input from any other part
2. Pretend there is a part of the input you don't know and predict that

我们看一些例子。

### Pretext Task: Rotation Prediction

![image-20261124235804255](https://files.seeusercontent.com/2026/11/24/7Zqs/image-20261124235804255.png)

在这个 task 中，model 的任务是预测 image 的 rotation angle 。

dataset 的准备时，每张 image 都会随机转一个角度。因此这就是一个 4-class classification 的任务。

> **Core Intuition:** A model can recognize an object's correct rotation only if it's aware of the concepts of the object depicted in the image.

![image-20261124235948330](https://files.seeusercontent.com/2026/11/24/vyX6/image-20261124235948330.png)

如果 model 能认出角度，by right 它对整张 image 肯定是有一定的认知的。

#### How to Judge the Pretext Task?

当然，完成 definition 之后，我们可能会需要去评判这个任务是否 ok 。一个比较直观的方式是，看我们定义的这个任务做了之后，对我们真正想解的 downstream task 的影响。比如，这篇 paper 是这么做的

![image-20261125001458814](https://files.seeusercontent.com/2026/11/24/Ne5c/image-20261125001458814.png)

主要是左右两张图，看一下。

For (a), 红色的 object recognition accuracy of supervised model 相当于一个 upper bound 。这个是纯 supervised 的 model 能达到的结果；黄色的线就是 SSL training 之后坐在这个上面，可以发现随着 training epoch 的增加，确实能提升，甚至逼近单纯用 supervised learning 的 model 

For (b), 相比较的应该是 supervised 的方法和 SSL 的方法的 accuracy 。可以发现的事情是在 label 比较少的情况下，SSL 的方法确实有优势。

#### How SSL helps downstream task?

接下来，作者想回答的问题是，在这个 neural network 里，到底是哪一些 layer 对 downstream task 有所帮助呢？这个东西可以让我们理解

* 可能有一些 layer 是学到了通用的 representation 怎么生成的
* 有一些 layer 则需要 supervised learning 才能有帮助

![image-20261125002036224](https://files.seeusercontent.com/2026/11/24/f2gJ/image-20261125002036224.png)

我们看这个实验。分别是3、4、5层的 neural network train 在 SSL 这个任务上，表格记录的是不同的 layer 在 downstream task finetune 之后的结果好坏。

* 前面的 layer 被 finetune 之后，效果还是不错的
* 但如果是后面的 layer，比如最后的去 finetune ，效果就不太好了，差距很大

这能说明的大概是，比较 deep 位置的 layer 会变得更加 SSL-task specific，这样的话就不太适合 finetune 在 downstream task 上了；反而是 shallow 的部分，这些 layer 产生的 embedding 或者 representation 比较通用，适合被 finetune 。

然后呢，作者又做了一个实验，就是看 SSL 的 model 和 supervised model 关注的点是不是一样的

![image-20261125002650248](https://files.seeusercontent.com/2026/11/24/2bQj/image-20261125002650248.png)

> 事实就是这两个 model 的 attention 居然还有几分相似。

### Pretext Task: Relative Position Prediction

接下来是另一个任务。这个任务叫 relative position prediction 。

这个任务的做法是，把一个照片选一个位置叫做 anchor ，随后，构建一个 $3 \times 3$ 的 grid ，每个方块称为 patch 分别标号 $1, ..., 8$ ，目的是预测相对于这个 anchor ，每个小 patch 的顺序。

因此这就变成了一个 8 分类的问题。

![image-20261127101150956](https://files.seeusercontent.com/2026/11/27/0ddI/image-20261127101150956.png)

> **Core Intuition:** 通过 learn 不同小 patch 的相对位置，一个 model 必须去理解 spatial context 才能 infer 好这个相对位置的资讯。

### Pretext Task: Jigsaw Puzzle

另一个类似的切分的 pretext task 叫 Jigsaw Puzzle 

![image-20261127101650447](https://files.seeusercontent.com/2026/11/27/Dj2j/image-20261127101650447.png)

这个任务里，也是切 $3 \times 3$ 的 grid ，不过是会**随机打乱顺序**。model 的任务是预测 the index of each permutation

因此这个任务更加复杂。按照排列而言，会有 $9!$ 种排列方式，这个任务更加复杂。因此可能 model 需要更强的认知能力才能学得很好。

![image-20261127101854630](https://files.seeusercontent.com/2026/11/27/Wv5v/image-20261127101854630.png)

* 比较 shallow 的 layer 会倾向于 learn 一些 general 的 visual concepts
* 而深层次的 layer 会更加 specific 在我们定义的 pretext task 上

### Pretext Task: Image Coloring

这个任务是说，给一张黑白尺度的照片，model 要学会怎么还原它成为 color image 的。

![image-20261127102142427](https://files.seeusercontent.com/2026/11/27/Ck1j/image-20261127102142427.png)

* 这个任务本身是一种 low-level vision task
* 不过它同样可以当作一种 high-level vision 的 representation learning 手段

### Pretext Task: Image Inpainting

这个就有点像挖空然后补全的任务。

![image-20261127102313631](https://files.seeusercontent.com/2026/11/27/v5mG/image-20261127102313631.png)

> **Core Intuition:** model 肯定要学会 learn 一些有用的 representation 才能 reconstruct 这个 original input 的 image

### Pretext Task for Videos: Frame Order Validation

那我们看一下除了 image 这个 modality ，还有什么其他的 modality 。比如 Video ，在这个 modality 之下，我们多了一个 temporal 的讯息。

因此，这促使 researchers 想到，是否可以把 order of video frames 当作一种 pretext task？毕竟这个一定程度上可以反映出一些 reasoning / physical 上的逻辑。

> **Core Intuition:** Solving this task may require low-level physics (gravity pulls down, smoke rises, water flows downward) and high-level reasoning (fish swim forward; an egg can break but not be unbroken).

![image-20261127103100558](https://files.seeusercontent.com/2026/11/27/rO0z/image-20261127103100558.png)

### Pretext Task for Videos: Arrow of Time

既然可以看 video 的 order ，那当然也有第二个有意思的点，就是看 video 是正着放的还是倒着放的。

![image-20261127103205666](https://files.seeusercontent.com/2026/11/27/i4Qc/image-20261127103205666.png)

### Pretext Task for Videos: Middle Frame Prdiction

Image 可以挖空补全，那 video 当然也可以。只要挖掉中间那一个 frame 不就好了吗

![image-20261127103256217](https://files.seeusercontent.com/2026/11/27/e8Oq/image-20261127103256217.png)

### Summary of Pretext Tasks

* In designing pretext tasks, the idea is we want models are forced to **learn good representation** to solve these pretext tasks.
  * Moreover, these representations, can surely be used to the related downstream tasks.
* We often do not really care about the performance of the pretext tasks.
* What we really care about is the performance of the target downstream tasks.
* And, **fully supervised learning still performs better**.

And, the pretext tasks can be combined!

![image-20261127103542327](https://files.seeusercontent.com/2026/11/27/ff2W/image-20261127103542327.png)

* For example, in this paper, the author proposed four pretext tasks to train one model.

### Issues of Pretext Tasks

One important thing is, designing individual pretext tasks is tedious... And the learnt representation may be tied to specific pretext tasks, rather than general tasks.

![image-20261127103744977](https://files.seeusercontent.com/2026/11/27/nyH2/image-20261127103744977.png)

**This is related to generalization problems.**

So, can we design a more **general pretext task**?

> e.g., 做 semantic analysis, 在代理任务上可以做，在 downstream task 上也可以做

![image-20261127103849264](https://files.seeusercontent.com/2026/11/27/5tbX/image-20261127103849264.png)

Of course! The **contrastive learning** can help.

## Contrastive Learning and Its Loss Functions

在 contrastive learning 的世界里，我们主要有三种 sample 。

* $x$: **Anchor sample**, used for comparision base
* $x^+$: **Positive sample**, defined as $x$'s variants, will be attracted to anchor sample $x$
* $x^-$: **Negative sample**, defined as $x$'s different sampe, will be repelled from anchor sample $x$

![image-20261127220501588](https://files.seeusercontent.com/2026/11/27/3Zhu/image-20261127220501588.png)

**Core idea:**
$$
\mathrm{Similarity} (f(x), f(x^+)) >> \mathrm{Similarity} (f(x), f(x^-))
$$
where $f(\cdot)$ stands for encoded embedding of a sample, this can be viewed as the feature of corresponding sample

> Given a pre-defined similarity function, we should learn a model $f()$ that produces representation with **high similarity for positive pairs $(x. x^+)$** and **low similarity for negative pairs $(x, x^-)$**.

这里自然就引发了一个问题，怎么衡量 item 之间的 sample 是否是相似的呢？

### Basic Contrastive Loss

One of the earliest contrastive training objectives can be written as,

* Given a pair of inputs $(x_i, x_j)$, it **minimizes** embedding distance for **the same class**, and **maximizes** it **for different classes**

$$
\mathcal{L}_{contrastive} (\mathbf{x}_i, \mathbf{x}_j, \mathbf{\theta}) = \mathbb{1}[y_i = y_j] ||f_{\theta}(\mathbf{x}_i) - f_{\theta}(\mathbf{x}_j) ||_2^2 + \mathbb{1}[y_i \neq y_j] \max (0, \epsilon - ||f_{\theta}(\mathbf{x}_i) - f_{\theta}(\mathbf{x}_j) ||_2)^2
$$

* 前一项很明显代表的是如果 sample $i$ 和 sample $j$ 是一类事物的情况，这时候应该 minimize encoded embedding
* 后一项就是 $i$ 和 $j$ 不是同一类事物的情况，这个时候就要 maximize 两个 embedding 之间的距离了

![image-20261127222448000](https://files.seeusercontent.com/2026/11/27/Xp2p/image-20261127222448000.png)

### Triplet Loss

在这个 loss 的设计上，我们需要三个东西，一个 anchor input $x$, 然后针对它选一个 positive sample $x^+$ 和 negative sample $x^-$

![image-20261127222521406](https://files.seeusercontent.com/2026/11/27/znK0/image-20261127222521406.png)

本质还是拉近推远，不过写成
$$
\mathcal{L}_{triplet} (\mathbf{x}, \mathbf{x}^+, \mathbf{x}^-) = \sum_{\mathbf{x} \in \mathcal{X} } \max (0, ||f(\mathbf{x}) - f(\mathbf{x}^+)||_2^2 - ||f(\mathbf{x}) - f(\mathbf{x}^-)||_2^2 + \epsilon)
$$
前面的一项是 minimize similar embedding distance ，后面是 maximize dissimilar embedding distance

### Lifted Structured Loss

这个 loss 的思路是，我们希望用所有 pairwise edges within one training batch 去计算 loss

![image-20261127222933926](https://files.seeusercontent.com/2026/11/27/Tmp9/image-20261127222933926.png)

这就很明显，蓝色的部分我们推远，红色的部分我们拉近

![image-20261127222956586](https://files.seeusercontent.com/2026/11/27/qBf9/image-20261127222956586.png)

* 要注意的是，后面的推远过程中，我们希望的是找到最难的 negative sample ，这被称为 hard negative sample

### InfoNCE Loss

这是目前最常用的一类 contrastive learning loss 。

Given 1 positive sample and $M$ negative samples, we have

![image-20261127223121100](https://files.seeusercontent.com/2026/11/27/5oiF/image-20261127223121100.png)

* Very similar to the cross-entropy loss for a $(M+1)$ class softmax classifier
* Formluate contrastive learning as a $(M + 1)$ class classification problem, i.e., instance-level descrimination
  * 也就是说，我们 input one sample $x$, 希望 model 去分类说 $x$ 最像哪一个 sample $\rightarrow$ of course the most similar sample is $x^+$ :)

## Contrastive Learning Frameworks

在介绍了这一堆用来做 contrastive learning 的 loss 之后，我们肯定还是需要 apply them in real scenarios 的，这样的话就有必要介绍一些有用的 contrastive learning frameworks了。

### SimCLR: A Simple Framework for Contrastive Learning

![image-20261127223449191](https://files.seeusercontent.com/2026/11/27/2myX/image-20261127223449191.png)

简单来讲，这篇 paper 有两个比较重要的 Takeaway

1. Use **data augmentation** to generate positive samples
2. Add a **projection head** $g(\cdot)$ (e.g., can be an MLP layer) for contrastive learning

As for data augmentation, it may be

![image-20261127223629238](https://files.seeusercontent.com/2026/11/27/7ncX/image-20261127223629238.png)

我们可以看下面这个图：

![image-20261127223614408](https://files.seeusercontent.com/2026/11/27/Gz1x/image-20261127223614408.png)

可以看到，同一个 inptu 丢进来

1. 经过一个 data augmentation 得到 $\mathbf{\tilde{x}}_i$ 和 $\mathbf{\tilde{x}}_j$
2. 这里先过一个 model $f(\cdot)$ , 这个就是我们要 train 的 encoder model ，得到两个 representation $\mathbf{h}_i$ 和 $\mathbf{h}_j$
3. 接着过一个用来保护 $f(\cdot)$ 的东西，我们称作 $g(\cdot)$ ，得到$z_i, z_j$
4. 然后就要做 minimize similarity 了

那，nevative 呢？这里很简单，直接把一个 batch 中所有其他的 item 都当作 negative samples

![image-20261127224040184](https://files.seeusercontent.com/2026/11/27/og6Q/image-20261127224040184.png)

#### Conclusion

![image-20261127224108662](https://files.seeusercontent.com/2026/11/27/tbL5/image-20261127224108662.png)

这里一个很有意思的点是，加入的哪一个用来保护的 projection head $g(\cdot)$ 可以提升 representation learning 的能力，可以看上面的左边那张图

> 一个解释是，如果没有 $g(\cdot)$ ，直观来说， $h_i$ 是会被强行去 fit 我们的 contrastive learning 的任务，这样的话就很难达成我们前面说的希望 model 能 learn 到关于 input 的 general feature 了。

后面的实验又说明了一个点，就是对 `SimCLR` 来讲，它需要更大的 `batch_size` 才能 learn 更好。

![image-20261127224331870](https://files.seeusercontent.com/2026/11/27/kkT8/image-20261127224331870.png)

于是……后来人就希望改进这个。

### Barlow Twins

![image-20261127224405124](https://files.seeusercontent.com/2026/11/27/9lZb/image-20261127224405124.png)

我们首先来看 Barlow Twins 这个东西。它的想法是，与其直接测两根 embedding 的 L2-Norm ，可能测 matrix 之类的来当作 similarity 是更好的选择。

![image-20261128002056867](https://files.seeusercontent.com/2026/11/27/atL0/image-20261128002056867.png)

在这个 idea 下，在 image 做 data augmentation 后，会得到两个 embedding $Z^A, Z^B$ 。两个 vector 相乘就可以得到我们的 Empirical Cross-correlation matrix ，记做 $\mathcal{C}$ . $\mathcal{C}_{ii}$ 代表的是第 $i$ 个 feature 在两个 vector 上的部分，我们希望这个 cross-correlation matrix 像一个 identital matrix $\mathcal{I}$ .

![image-20261128002538570](https://files.seeusercontent.com/2026/11/27/pN9e/image-20261128002538570.png)

* 对角线上，我们期望比较接近 1 ，因为这样的话意味着同一个 feature learn 到的东西是一致的，也就是 make the embedding invariant to the distortions applied
* 其他地方希望比较小，这样的话意味着 to decorrelate the embeddings of different samples

### MoCo: Momentum Contrast

![image-20261128002821429](https://files.seeusercontent.com/2026/11/27/Y3hg/image-20261128002821429.png)

这篇文章的出发点就是我们提到 `SimCLR` 的那个 concern 

> 既然 `SimCLR` 需要一个 large batch size 才能 train 得好，我们能不能想办法节省 GPU 呢，这样就是一种提升了。

因此， `MoCo` 提出了一种方案，就是说，我们保留一个 queue ，用来存放一些 negative samples 的 key 。然后在这些 query 和 key 上去 calculate gradients and update the encoder

![image-20261128003057064](https://files.seeusercontent.com/2026/11/27/lUw7/image-20261128003057064.png)

我们看来，这里分成了两种 encoders

* 要被 train 的 encoder : 这个依旧是处理 anchor item $x^{query}$ 的部分，我们的目标还是让这个 encoder 能够通过 contrastive learning 学到比较好的 representation
  * Compute gradients and update the encoder only through the queries.
* momentum encoder: 这个是处理之前的 historical input items 的部分，它的 input 是之前做 training 的时候每个 step 丢进来的 sample 。这些 sample 此时被当作 negative 的 key 来使用。我们会把它们和 input 的 anchor 做 similarity 的计算，从而去得到最终的 contrastive loss
  * 要注意的是，这里不同 step 的 input embedding，是由不同的 model 产生的。所以 feature 也会变化
  * Decouple min-batch size with the number of keys can support a large number of negative samples
  * This encoder is slowly progressing through the momentum update
    * 这样就强迫它要 update 得慢一点
    * 好处？

### MoCo V2: Improved Baselines with Momentum Contrastive Learning

![image-20261128003527004](https://files.seeusercontent.com/2026/11/27/9cIy/image-20261128003527004.png)

* 这里就很简单了，就是把 `MoCo` 和 `SimCLR` 结合起来。同时做了一个 `MoCo` + projection head 的 variant
* 此外，还有更强的 data augmentation 方式

![image-20261128003632357](https://files.seeusercontent.com/2026/11/27/Hpd7/image-20261128003632357.png)

* 可以看到测试了 MLP head; extra blur data augmentation; and cosine learning rate schedule

### BYOL: Bootstrap Your Own Latent

![image-20261128003727340](https://files.seeusercontent.com/2026/11/27/3Gfy/image-20261128003727340.png)

这篇文章的出发点还是意图解决前面提到的 large batch size 问题。

> 之前的问题出在，我们是需要大量的 negative samples 的。能不能大胆一点不要任何 negative samples, but only positive samples 呢？

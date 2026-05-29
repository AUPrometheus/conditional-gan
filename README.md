# MNIST Conditional GAN

## Project Overview

This project extends a standard GAN into a **Conditional GAN (cGAN)** capable of generating specific MNIST digits on demand.

Instead of generating arbitrary digits, the model receives both:

* A random noise vector
* A digit label

This allows the generator to control which digit class is produced.

For example:

```text
Label = 3
→ Generate a digit 3

Label = 8
→ Generate a digit 8
```

---

## Dataset

MNIST handwritten digits:

* 70,000 grayscale images
* Resolution: 28×28
* Classes: 0–9

Images were normalized to:

```text
[-1, 1]
```

before training.

---

## Why Conditional GANs Are Useful

Conditional generation enables controlled image synthesis.

Applications include:

* Image generation by class
* Data augmentation
* Style-conditioned generation
* Text-to-image systems
* Guided generative models

Many modern generative systems build on similar conditioning principles.

---

## What This Project Taught Me

This project helped me understand how conditioning information can be incorporated into generative models.

The most important insight was that generation can be controlled without changing the fundamental GAN framework. By providing additional context through labels, the model learns not only how to generate realistic images but also how to generate the specific image requested.

The project also demonstrated the importance of embeddings, conditional inputs, and guided generation, which are foundational ideas behind many modern generative AI systems.

---

## Conditional GAN Architecture

---

### 1. Conditioning Gives the Generator Control

In a normal GAN:

$$
G(z) \rightarrow x_{fake}
$$

The generator only receives random noise.

In a conditional GAN:

$$
G(z, y) \rightarrow x_{fake}
$$

where:

- \(z\) is the random latent vector
- \(y\) is the class label

This means the generator has information about which digit it should produce.

---

### 2. The Discriminator Also Needs the Label

The discriminator is also conditioned:

$$
D(x, y) \rightarrow real/fake
$$

This is important because the discriminator is not only checking whether the image looks real. It is also checking whether the image matches the provided label.

For example, a realistic image of a 7 should be rejected if it is paired with label 3.

This forces the generator to learn label-consistent generation.

---

### 3. Conditional GAN Objective

The discriminator loss is:

$$
L_D =
BCE(D(x_{real}, y), 1)
+
BCE(D(G(z,y), y), 0)
$$

The generator loss is:

$$
L_G =
BCE(D(G(z,y), y), 1)
$$

The generator is rewarded only when the discriminator believes the generated image is real under the given label.

---

### 4. Label Encoding Turns Class Information Into Model Input

Instead of using one-hot vectors directly, the model learns an embedding for each digit class.

The generator receives:

$$
[z, e(y)]
$$

where:

- \(z\) is the latent noise vector
- \(e(y)\) is a learned embedding of the digit label

The embedding is concatenated with the latent vector before being passed through the generator.

For the discriminator, each label is projected into a learned 28×28 conditioning map that is concatenated with the image:

$$
[x, m(y)]
$$

where \(m(y)\) is the label-conditioning map.

This conditioning mechanism allows the generator to produce class-specific images while enabling the discriminator to verify that the generated image matches the requested label.

---


### 5. Conditioning Changes the Meaning of the Latent Space

In the unconditional GAN, the latent vector controls both digit identity and style.

In the conditional GAN, the label controls digit identity, so the latent vector can focus more on variation within that class.

For example:

```text
label = 3
z controls handwriting style, thickness, rotation, and shape variation
```

This separation makes generation more controllable.

---

### 6. Why the Output Grid Is Important

The generated grid is not just a visualization. It tests whether the model actually learned conditional generation.

If each row corresponds to a digit label, then the row should contain that digit.

This checks two things at once:

1. image realism
2. label consistency

A cGAN is only successful if it does both.


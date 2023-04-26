![social-image](https://user-images.githubusercontent.com/15677328/234448659-76196d03-6196-4a5f-9dff-27e0ce4309b1.jpg)

# 🎉🎉 The Frontend Codes are Open Sourced! 🎉🎉

## [`carefree-drawboard`](https://github.com/carefree0910/carefree-drawboard) 🎨 is an Infinite Drawboard in `Python`, hope you enjoy it!

[![Tweet](https://img.shields.io/twitter/url/http/shields.io.svg?style=social)](https://twitter.com/intent/tweet?text=AI%20Magics%20meet%20Infinite%20draw%20board!&url=https://github.com/carefree0910/carefree-creator&via=carefree0910&hashtags=stablediffusion,pytorch,developers)

> Sometimes my poor cloud server will be on **FIRE** 🔥. You can know where your tasks are queued as shown in [this section](#is-it-free), but personally I'll always recommend you to try [local deployment](#webui--local-deployment)!

An open sourced, AI-powered creator for everyone.

- [WebUI](https://creator.nolibox.com/guest) (Recommended!)
  - We also recommend to launch a [Google Colab](https://colab.research.google.com/github/carefree0910/carefree-creator/blob/dev/tests/server.ipynb) server for this WebUI!
  - 我们也提供了一份详尽的、[中文版本的 Google Colab](https://colab.research.google.com/github/carefree0910/carefree-creator/blob/dev/tests/server_zh.ipynb) 哦！
- [Google Colab](https://colab.research.google.com/github/carefree0910/carefree-creator/blob/dev/tests/demo.ipynb) (Very limited features, but very customizable!)

> This repo (`carefree-creator`) contains the backend server's codes, the **WebUI** codes (`noli-creator`) will be open sourced as well if it gains enough interests 😉.


# Table of Content

- [🎉🎉 The Frontend Codes are Open Sourced! 🎉🎉](#-the-frontend-codes-are-open-sourced-)
  - [`carefree-drawboard` 🎨 is an Infinite Drawboard in `Python`, hope you enjoy it!](#carefree-drawboard--is-an-infinite-drawboard-in-python-hope-you-enjoy-it)
- [Table of Content](#table-of-content)
- [tl;dr](#tldr)
- [WebUI \& Local Deployment](#webui--local-deployment)
  - [Here is a Google Colab solution (Recommended!)](#here-is-a-google-colab-solution-recommended)
- [Image Generating Features](#image-generating-features)
  - [Text to Image](#text-to-image)
  - [Generate Variations](#generate-variations)
  - [Sketch to Image](#sketch-to-image)
    - [One more thing](#one-more-thing)
    - [General Image to Image translation](#general-image-to-image-translation)
  - [Generate Circular (Tiling) Textures](#generate-circular-tiling-textures)
  - [Generate Better Anime images](#generate-better-anime-images)
  - [Negative Prompt](#negative-prompt)
  - [Inspect / Copy / Import Parameters](#inspect--copy--import-parameters)
    - [🌟Advanced Usage](#advanced-usage)
  - [Presets](#presets)
    - [Use Preset Capsules](#use-preset-capsules)
    - [Use Preset Panel](#use-preset-panel)
  - [Outpainting (Experimental)](#outpainting-experimental)
  - [Landscape Synthesis (Experimental)](#landscape-synthesis-experimental)
    - [What determines the size of the generated image?](#what-determines-the-size-of-the-generated-image)
    - [I see many 'holes' in your example, do they matter?](#i-see-many-holes-in-your-example-do-they-matter)
- [Image Processing Features](#image-processing-features)
  - [Super Resolution](#super-resolution)
  - [Inpainting](#inpainting)
  - [Erase \& Replace](#erase--replace)
- [Advanced Usages](#advanced-usages)
  - [Custom Checkpoints](#custom-checkpoints)
  - [Textual Inversion](#textual-inversion)
    - [Features](#features)
    - [Usage](#usage)
- [Installation](#installation)
  - [Hardware Requirements](#hardware-requirements)
  - [pip installation](#pip-installation)
    - [Run](#run)
  - [Docker](#docker)
    - [Prepare](#prepare)
    - [Build](#build)
    - [Run](#run-1)
- [Q\&A](#qa)
    - [Where are my creations stored?](#where-are-my-creations-stored)
    - [How do I save / load my project?](#how-do-i-save--load-my-project)
    - [How can I contribute to `carefree-creator`?](#how-can-i-contribute-to-carefree-creator)
    - [How can I get my own models interactable on the **WebUI**?](#how-can-i-get-my-own-models-interactable-on-the-webui)
      - [Handy way](#handy-way)
      - [Advanced way](#advanced-way)
      - [API Mappings](#api-mappings)
    - [Why no `GFPGAN`?](#why-no-gfpgan)
    - [Is it FREE?](#is-it-free)
    - [Do you like cats?](#do-you-like-cats)
    - [What about dogs?](#what-about-dogs)
    - [Why did you build this project?](#why-did-you-build-this-project)
    - [How is this different from other WebUIs?](#how-is-this-different-from-other-webuis)
    - [Will there be a Discord Community?](#will-there-be-a-discord-community)
    - [What is `Nolibox`???](#what-is-nolibox)
- [Known Issues](#known-issues)
- [TODO](#todo)
- [Credits](#credits)

# tl;dr
- An **infinite draw board** for you to save, review and edit all your creations.
- Almost EVERY feature about Stable Diffusion (txt2img, img2img, sketch2img, **variations**, outpainting, circular/tiling textures, sharing, ...).
- Many useful image editing methods (**super resolution**, inpainting, ...).
- Integrations of different Stable Diffusion versions (waifu diffusion, ...).
- GPU RAM optimizations, which makes it possible to enjoy these features with an **NVIDIA GeForce GTX 1080 Ti** (*)!

> *: As the project grows more and more complicated, I have to introduce a lazy-loading technique to exchange GPU RAM with RAM. See [this section](#hardware-requirements) for more details.

It might be fair to consider this as:
- An AI-powered, open sourced(*) **Figma**.
- A more 'interactable' **Hugging Face Space**.
- A place where you can try all the exciting and cutting-edge models, together.

> *: The **WebUI** codes are not open sourced **yet**, but we are happy to open source them if it is truely helpful 😉.


# WebUI & Local Deployment

## [Here](https://colab.research.google.com/github/carefree0910/carefree-creator/blob/dev/tests/server.ipynb) is a Google Colab solution (Recommended!)
> [Here](#installation) is the local installation guide.

Since `carefree-creator` is a (fairly) stand-alone FastAPI service, it is possible to use our hosted **WebUI** along with your local server. In fact, we've already provided a switch for you:

<img width="669" alt="use-local-server" src="https://user-images.githubusercontent.com/15677328/234448729-7622f87b-d396-481e-96ce-649703c913a4.png">

> The left-most, hand drawing cat is my creation, and `carefree-creator` helped me 'beautify' it a little bit on the right 🤣.
> 
> We will show you how to perform `sketch2img` in [this section](#sketch-to-image).

To make things fancy we can call it a 'Decentralized Deployment Method' (🤨). Anyway, with local deployment, you can then utilize your own machines to avoid waiting my poor cloud server to generate the images for one or few minutes. What's more, since you deployed for yourself, it will be FREE forever!

> This also reveals the goal of `carefree-creator`: we handle the messy **WebUI** parts for you, so you can focus on developing cool models and algorithms that can later seamlessly integrate into it.
> 
> And, with the possibility to deploy locally, you don't have to wait for me to update my poor cloud server. You can simply make a pull request to the `carefree-creator` and tell me: hey, get this feature to the **WebUI** 😆. And after I updated the **WebUI**, you can already play with it on your local machines!
> 
> And of course, as mentioned before, if it gains enough interests, we are happy to open souce the **WebUI** codes as well. In this case, you will have the ability to complete the whole cycle: you can develop your own models, wrap them around to expose APIs, modify **WebUI** to interact with these APIs, and have fun! You can keep your own forks if you want to make them private, or you can make pull requests to the main fork so everyone in the world can also enjoy your works!


# Image Generating Features

Image generating features really opens a brand new world for someone who wants to create but lack of corresponding skills (just like me 🤣). However, generating one single (or, a couple) image at a time without the ability to review/further edit them easily makes creation harder than expected. That's why we support putting all generated images on one single **infinite draw board**, and support trying almost every cool image generating features, together.

The features listed in this section hide behind that picture-icon on the left:

<img width="379" alt="image-generating-icon" src="https://user-images.githubusercontent.com/15677328/234448863-76a83989-62ef-4d0c-8aa9-1663a97ee2e9.png">

## Text to Image

This is the most basic and fundamental feature:

![Text to Image](https://github.com/carefree0910/datasets/releases/download/static/text_to_image.gif)

But we added something more. For example, you can choose the style:

![Text to Image With Style](https://github.com/carefree0910/datasets/releases/download/static/text_to_image_with_style.gif)

And as you can see, there are some other options as well - we will cover most of them in the following sections.

## Generate Variations

<details>
<summary>GIF</summary>
<img src="https://github.com/carefree0910/datasets/releases/download/static/variation_generation.gif" alt="Variation Generation" />
</details>

A very powerful feature that we support is to generate variations. Let's say you generated a nice portrait of `komeiji koishi`:

![koishi0](https://user-images.githubusercontent.com/15677328/234448966-30251487-9b68-4d5f-9ced-af4bf6b4b6dd.jpg)

As I've already highlighted, there is a panel called **Variation Generation**. You can simply click the `Generate` button in it and see what happens:

![koishi1](https://user-images.githubusercontent.com/15677328/234448991-2b76f7db-f759-4dd4-980d-e205cf50dc63.jpg)

Another `komeiji koishi` appears!

You might have noticed that you can adjust the `Fidelity` of the variation, it indicates how 'similar' the generated image will be to the original image. By lowering it a little bit, you can get even more interesting results:

![koishi2](https://user-images.githubusercontent.com/15677328/234449019-aad3c101-15bc-44d3-8c9b-802085ff2880.jpg)

Cool!

And why not generate variations based on the generated variations:

![koishi3](https://user-images.githubusercontent.com/15677328/234449088-e3939dff-fea8-47ed-95db-998a62664288.jpg)

The last `komeiji koishi` somehow mimics the art style of `ZUN` 😆!

## Sketch to Image

<details>
<summary>GIF</summary>
<img src="https://github.com/carefree0910/datasets/releases/download/static/image_translation.gif" alt="Image Translation" />
</details>

We support 'translating' any sketches to images with the given prompt. Although it is not required, we recommend adding an 'Empty Node' (with the 'plus' icon on the top) as a 'canvas' for you to draw on:

<img width="942" alt="sketch0" src="https://user-images.githubusercontent.com/15677328/234449114-14fde5b5-2129-4862-92a0-b2a43ca81df4.png">

> You might notice that there is an `Outpainting` panel on the left when you select an Empty Node. We will cover its usage in [this section](#outpainting-experimental).

After our 'canvas' is ready, you can trigger the 'brush' and start drawing!

<img width="941" alt="sketch1" src="https://user-images.githubusercontent.com/15677328/234449128-30a8f75e-48cf-4730-bcca-f407388a3f09.png">

> The position doesn't really matter, we will always center your sketch before uploading it to our server 😉.

Once you are satisfied with your wonderful sketch, click the `Finish` button on the right, your drawing will then turn into a selectable Node, and an `Image Translation` panel will appear on the left:

<img width="942" alt="sketch2" src="https://user-images.githubusercontent.com/15677328/234449140-12776a23-3ad0-489e-9925-0b2ee818bf92.png">

> As you can see, the preview sketch does not contain the 'canvas', that's why we said the 'canvas' is not required.
> 
> When the sketch is uploaded to our server, we will fill the background with white color - so don't use white color to draw 😆!

After inputing some related texts, you can scroll down the `Image Translation` panel and click the `Translate` button:

<img width="942" alt="sketch3" src="https://user-images.githubusercontent.com/15677328/234449154-0af1695b-ff72-4319-9444-e0c4f1f6e579.png">

And the result should be poped up in a few seconds:

![sketch4](https://user-images.githubusercontent.com/15677328/234449174-d9c08c12-172f-4e92-93dd-b4f97e743b36.jpg)

Not bad!

### One more thing

You don't actually need to worry whether your drawings could be recognized or not - it turns out that Stable Diffusion is pretty capable of recognizing them 😆:

![sketch5](https://user-images.githubusercontent.com/15677328/234449185-7ec45190-427e-4186-a1a5-a1ff67e32e39.jpg)

### General Image to Image translation

Although I'm using a built-in sketch-to-image to illustrate the concepts, the `Image Translation` is in fact a general `img2img` technique, so you can actually apply it to any images. For instance, you can apply it to the generated image:

![sketch6](https://user-images.githubusercontent.com/15677328/234449198-5dd1bba8-3016-4317-a2e7-3bcaf99d1bf9.jpg)

Seems that more details are added!

With this technique, you can actually upload your own images (for instance, the paintings that are drawn by kids), and turn them into an 'art piece':

![img2img](https://user-images.githubusercontent.com/15677328/234449231-1ccab684-57cb-45f3-b739-def7b69b52d1.jpg)

## Generate Circular (Tiling) Textures

<details>
<summary>GIF</summary>
<img src="https://github.com/carefree0910/datasets/releases/download/static/circular_textures.gif" alt="Circular Textures" />
</details>

So what are circular textures? Circular textures are images that can be 'tiled' together, and it is easy to specify `carefree-creator` to generate such textures by toggling the corresponding switch:

![circular-textures0](https://user-images.githubusercontent.com/15677328/234449288-4ff4a41e-08a5-4eb6-9b07-7c22d2a766ac.jpg)

Hmm, nothing special, right? That's because the magic only happens if you 'tile' them together:

![circular-textures1](https://user-images.githubusercontent.com/15677328/234449307-843600c9-48cf-4c76-8542-dd5e625afc01.jpg)

## Generate Better Anime images

Thanks to [Waifu Diffusion](https://github.com/harubaru/waifu-diffusion), we are able to generate better anime images by toggling the corresponding switch:

![waifu-diffusion](https://user-images.githubusercontent.com/15677328/234449345-92bc0e77-bba3-4e19-a09f-1756b0739fed.jpg)

## Negative Prompt

After selecting a **generated** image, we can see a `Negative Prompt` panel on the left:

![negative_prompt0](https://user-images.githubusercontent.com/15677328/234449407-e463063c-85f9-4dab-80f5-757210b920c6.jpg)

Where you can apply negative prompt to the selected image:

![negative_prompt1](https://user-images.githubusercontent.com/15677328/234449429-6f49c287-7207-40f0-a1f0-e41e59875f25.jpg)

## Inspect / Copy / Import Parameters

It's well known that x-Diffusion models need good 'prompts' to generate good images, but what makes good 'prompts' remains mystery. Therefore, we support inspecting parameters of every generated image:

![inspect-parameters](https://user-images.githubusercontent.com/15677328/234449459-04620ec0-18ca-4a04-b5e5-0fd0269bb97f.jpg)

You can copy the `parameters` with the little `Copy` button, and the copied `parameters` can then be pasted to the `Parameters to Image` panel on the left:

![parameters-to-image](https://user-images.githubusercontent.com/15677328/234449481-3a03e5da-040c-4dcc-8396-ab737404a818.jpg)

In this way, all the creations will be sharable, reproducible and (sort of) understandable!

### 🌟Advanced Usage

With the ability to copy / import the `parameters`, we can actually access to the 'bleeding-edge' features that have not yet introduced to the WebUI. For instance, you might have already noticed that we cannot adjust the `seed`, `steps`, `guidance_scale`, ... of the generation process, but we can actually set them up in the `parameters`:

```json
{
  "type": "txt2img",
  "data": {
    "w": 704,
    "h": 512,
    "text": "a beautiful, fantasy landscape, HD",
    "use_circular": false,
    "is_anime": false,
    "seed": 692615800,
    "num_steps": 50,
    "guidance_scale": 7.5,
    "timestamp": 1665914359287
  }
}
```

Pretty straight forward, isn't it? 😉

## Presets

If you want to generate some really fancy images (like the ones that fly around the internet these days), a good starting point is to use our presets.

> And by leveraging the `Inspect Parameters` function metioned in the previous section, we can understand what prompts / parameters are used behind these results, and possibly 'learn' how to master these models!

### Use Preset Capsules

If you scroll down the `Text to Image` panel, you will see a `Try these out!` section with many 'capsules':

![preset-capsules](https://user-images.githubusercontent.com/15677328/234449536-6b47fa3c-58d2-4272-bb2a-4cccee06790e.jpg)

We will generate the corresponding images if you click one of these capsules.

### Use Preset Panel

We also provide a Preset Panel on the left (that nice, little, Pokémon-ish icon 🤣):

![preset-panel](https://user-images.githubusercontent.com/15677328/234449548-74938a9e-d273-4d77-b3d9-c547cea70c16.jpeg)

Currently we only support Generate Cats 🐱, but we will add more in the future (for instance, Generate Dogs 🐶)!

## Outpainting (Experimental)

We in fact support outpainting algorithm, but I shall be honest: that the Stable Diffusion model is not as good as the DALLE·2 model in this case. So I will simply put a single-image demonstration here:

![outpainting0](https://user-images.githubusercontent.com/15677328/234449567-0cdb70e6-f018-4fdb-81d0-5f05e24dc97f.jpeg)

- **0** - Create an Empty Node and drag it to the area that you want to outpaint on
  - It needs to be placed 'below' the original image. The keyboard shortcut is `ctrl+[` for Windows and `cmd+[` for Mac.
- **1** - Expand the `Outpainting` on the left and:
  - Input some texts in the text area.
  - Click the `Mark as Outpainting Area` button.
    - A nice little preview image should then pop up above the text area with this action.
- **2** - Click the `Outpaint` button and wait for the result.

It is likely that some goofy results will appear 🤣. In this case, you can undo it by `ctrl+z` / `cmd+z` and try it one more time. (Maybe) Eventually, you will get nice result.

But - there are some tricks here. If you are trying to outpaint a generated image, recall that you can [copy the parameters](#inspect--copy--import-parameters) of every generated image, so why not use exactly the same prompt to outpaint:

![outpainting1](https://user-images.githubusercontent.com/15677328/234449605-0fbd090f-bbeb-4a7b-b39f-f2913930c8db.jpg)

> That's a REALLY long prompt 😆!

And after a few tries, I get this result:

![outpainting2](https://user-images.githubusercontent.com/15677328/234449622-022d3666-878f-4d58-bed4-12b746a22c03.jpg)

Still far from good, but it's quite interesting!

## Landscape Synthesis (Experimental)

<details>
<summary>GIF</summary>
<img src="https://github.com/carefree0910/datasets/releases/download/static/landscape.gif" alt="Landscape" />
</details>

Another interesting feature is that you can do landscape synthesis, similar to `GauGAN`:

![landscape-synthesis0](https://user-images.githubusercontent.com/15677328/234449666-0f70ab62-cb00-467b-a42d-d335469a38ae.jpg)

But again, the result is quite unpredictable, so I will simply put a single-image demonstration here:

<img width="1060" alt="landscape-synthesis1" src="https://user-images.githubusercontent.com/15677328/234449681-e9bcba81-c8a7-4f52-8bdc-45f21ee4b73f.png">

- **0** - Click the landscape icon on the toolbar, and you will enter the 'Landscape drawing' mode.
- **1** - You will draw an area of the landscape per mouse down & mouse up. Before that, you can choose which type of landscape that you are going to draw on the right panel.
- **2** - You can draw wherever you want on the draw board, but better keep everything together.
- **3** - Once you are satisfied with your wonderful sketch, click the `Finish` button on the right, your drawing will then turn into a selectable Node, and a `Landscape Synthesis` button will appear on the right:

<img width="1059" alt="landscape-synthesis2" src="https://user-images.githubusercontent.com/15677328/234449695-594db9dc-1f05-4c93-a3a6-03c2b6e5109d.png">

Click it, and the result should be poped up in a few seconds:

![landscape-synthesis3](https://user-images.githubusercontent.com/15677328/234449707-f9aed350-5a21-47fe-b989-a1cc3518c84d.jpg)

Far from good, but not so bad!

### What determines the size of the generated image?

The generated image will have the same size as the sketch, so it will be dangerous if you accidentally submit a HUGE sketch without even noticing:

<img width="729" alt="landscape-synthesis4" src="https://user-images.githubusercontent.com/15677328/234449726-e8de7622-59b9-4e73-a971-970efdc92996.png">

The sketch looks small, but the actual size is `6765.1 x 4501.5`!! This happened because we support global scaling, and some huge stuffs will 'look small' on the draw board.

### I see many 'holes' in your example, do they matter?

I've implemented something like 'nearest search' to fill those holes, so don't worry: they should be working as expected in most cases!


# Image Processing Features

Apart from the image generating features, we also provided some rather stand-alone image processing features that can be used on any images. Our goal here is to provide an AI-powered toolbox that can do something difficult with only one or a few clicks.

The features listed in this section hide behind that magic-wand-icon on the left:

![image-processing-icon](https://user-images.githubusercontent.com/15677328/234449786-b2b249b3-eaa0-47a9-a7a8-fb864c1e6dcf.jpg)

## Super Resolution

Worried that the generated image is not high-res enough? Then our Super Resolution feature can come to rescue:

<img width="994" alt="super-resolution0" src="https://user-images.githubusercontent.com/15677328/234449809-810a115b-1c84-431a-8f55-a06063b872f8.png">

There are two buttons: `Super Resolution` and `Super Resolution (Anime)`. They are basically two versions from `Real ESRGAN`, where the former is a 'general' SR solution, and the latter does some optimizations on anime pictures.

By clicking one of these buttons, you will get a high-res image in a few seconds:

<img width="993" alt="super-resolution1" src="https://user-images.githubusercontent.com/15677328/234449825-6509b69c-26ca-41e3-b816-3e1bce8ea037.png">

As you can see, the result even looks like a vector graphic, nice!

> Although you can SR the already SR-ed image, the image size will grow exponentially (`4x` each), and soon explode my (or your, if you deployed locally) machine 😮!

## Inpainting

<details>
<summary>GIF</summary>
<img src="https://github.com/carefree0910/datasets/releases/download/static/inpainting.gif" alt="Inpainting" />
</details>

Annoyed that only a small part of a generated image is not what you want? Then our Inpainting feature can come to rescue. Let's say we've generated a nice portrait of `hakurei reimu`, but you might notice that there is something weird:

![inpainting0](https://user-images.githubusercontent.com/15677328/234449854-d756f42e-08b0-4bdd-9a14-11b5ae75795c.jpg)

So let's use our `brush` tool to 'overwrite' the weird area:

![inpainting1](https://user-images.githubusercontent.com/15677328/234449866-b51476b5-4712-4363-885e-9c44cd75c09d.jpg)

- **0** - Click the brush icon on the toolbar, and you will enter the 'brushing' mode.
- **1** - Trigger the `Use Fill` mode on the right, so it will be convenient to draw areas.
- **2** - Draw the contour of the target area, and the `Use Fill` mode will help you fill the center.

> The color could be any color, not necessary to be green 😉.

After clicking the `Finish` button on the right, the drawing will then turn into a selectable Node, and the `Inpainting` panel on the left can now be utilized:

![inpainting2](https://user-images.githubusercontent.com/15677328/234449879-cd0a9e4c-9dc9-410b-a6f2-8eed4b2416f7.jpg)

1. click the `Mark as Inpainting Mask` to mark your drawing as mask.
2. click the portrait, then click the `Mark as Image` to mark the portrait as background image.

Then the `Inpaint` button should be available, click it and wait for the result:

![inpainting3](https://user-images.githubusercontent.com/15677328/234449892-07f6b750-763c-4e77-9d4e-67e391e60b5e.jpg)

Not bad! But can we do something more?

...Yes! We can apply the `Super Resolution (Anime)` on the inpainted image. And here's the final result:

![inpainting4](https://user-images.githubusercontent.com/15677328/234449913-a5f3a8c7-cf48-42c5-b6e9-4f377939fbff.jpg)

Not perfect, but I'm pretty satisfied because what I've done is just some simple clicking 😆.

## Erase & Replace

The Erase & Replace feature utilized the latest SD-inpaiting model, and its usage is almost the same as the [Inpainting](#inpainting) feature, except you need to specify what you want to 'Replace' into the image:

![erase-and-replace](https://user-images.githubusercontent.com/15677328/234449944-755b11d0-3d07-42ed-a686-140c6b8304f3.jpg)


# Advanced Usages

## Custom Checkpoints

We now support using your own checkpoints to generate images, if you are using [Local Server](#webui--local-deployment):

<img width="241" alt="use-local-model0" src="https://user-images.githubusercontent.com/15677328/234449974-01f05234-ff6f-49fc-af46-d7f33f7d4c41.png">

After you toggled the `Use Local Model` switch, we'll do two things:
- fetch the available `version`s from your local server.
- scan the default model root (`cfcreator/apis/models`, where you can see a `put_your_sd_ckpt_here` file) and pick up the available `model`s.

The `version` means the backend `algorithm` used behind the features. For example, most of the Stable Diffusion features are using the `sd_v1.5` `version`, and will use the `sd_anime` `version` if `Use Anime-Finetuned Model` is toggled.

Here's the full list of `version`s:

<img width="306" alt="use-local-model1" src="https://user-images.githubusercontent.com/15677328/234449992-785a7a30-4740-4038-828c-ac9a5d5d4f61.png">

> In most cases, we only care about `sd_v1.5` and `sd_anime`.

This feature will be very useful if you want to use the WebUI features along with your own models. For example, if you want to use a specific version of `Waifu Diffusion`, you can simply download the checkpoint, put it into the `cfcreator/apis/models` folder, choose the `sd_anime` as the `version` and your `ckpt` as the `model`, press the `Switch to Local Model` button, and wait for the success message to pop up. After that, as long as you toggle the `Use Anime-Finetuned Model`, you will be using your own checkpoint to generate images!

If you only need your own checkpoint to generate images, it will be handy to choose the `sd_v1.5` as the `version`. In this case, we'll use your checkpoint by default.

> This process can be reversed by pressing the `Reset` button! 😉

## Textual Inversion

### Features

- Support all embeddings from [here](https://cyberes.github.io/stable-diffusion-textual-inversion-models/).
- Support multi-embedding for each token.
  - For instance, the embedding shape of this [`<pekora>`](https://huggingface.co/carefree0910/carefree-learn/resolve/main/tokens/pekora.pt) token, originated from [here](https://drive.google.com/file/d/1MDSmzSbzkIcw5_aw_i79xfO3CRWQDl-8/view), is `[8, 768]`, which means we will use `8` embeddings to represent the `<pekora>` concept.

### Usage

Basically, you just need to put the `pt` files in the `cfcreator/apis/tokens` folder (where you can see a `put_your_tokens_here` file), and each `pt` file should be a dictionary, where:
- Its key is the token.
- Its value is the embedding, and multi-embedding is supported.

Here's an example (you can download it [here](https://huggingface.co/carefree0910/carefree-learn/resolve/main/tokens/pekora.pt)):

```text
In [1]: torch.load("cfcreator/apis/tokens/pekora.pt")
Out[1]: 
{'<pekora>': tensor([[ 0.2215,  0.5360,  0.3351,  ..., -0.0127,  0.7670, -0.6736],
         [ 0.3607,  0.0284,  0.2156,  ..., -0.0976, -0.1588, -0.6090],
         [ 0.4083,  0.5128,  0.2997,  ...,  1.4237,  0.6810,  0.9344],
         ...,
         [-0.3016,  0.5349,  0.5534,  ..., -1.4518,  0.2553,  0.5909],
         [ 0.0146,  0.1349,  0.2838,  ..., -0.1080, -0.5861, -0.0564],
         [ 0.3456,  0.9846,  0.0444,  ..., -0.3427,  0.2672,  0.3489]],
        device='cuda:0')}
```

After you've put the tokens in the `cfcreator/apis/tokens` folder, simply launch the local server and we'll scan all the possible tokens for you. If we found any valid tokens, something like this will be printed:

```text
> Following tokens are loaded: <pekora>
```

And then you can utilize the loaded tokens directly in the WebUI:

![textual-inversion](https://user-images.githubusercontent.com/15677328/234450070-348fec60-8f18-4d8c-ab87-950508979aff.jpg)


# Installation

`carefree-creator` is built on top of `carefree-learn`, and requires:
- `Python>=3.8`
- `pytorch>=1.12.0`. Please refer to [PyTorch](https://pytorch.org/get-started/locally/)'s official website, and it is highly recommended to pre-install PyTorch with conda.

## Hardware Requirements

> Related issue: [#10](https://github.com/carefree0910/carefree-creator/issues/10).

This project will eat up 11~13 GB of GPU RAM if no modifications are made, because it actually integrates FIVE different SD versions together, and many other models as well. 🤣

There are two ways that can reduce the usage of GPU RAM - lazy loading and partial loading, see the following [`Run`](#run) section for more details.

## pip installation

```bash
pip install carefree-creator
```

If you are interested in the latest features, you may use `pip` to install from source as well:

```bash
git clone https://github.com/carefree0910/carefree-creator.git
cd carefree-creator
pip install -e .
```

### Run

`carefree-creator` builds a CLI for you to setup your local service. For instance, we can:

```bash
cfcreator serve
```

If you don't have an NVIDIA GPU (e.g. mac), you may try:

```bash
cfcreator serve --cpu
```

If your GPU RAM is not large enough, you may try:

```bash
cfcreator serve --lazy
```

> With the `--lazy` flag, the models will be loaded to RAM, and only the executing model will be moved to GPU RAM.
> 
> So as an exchange, your RAM will be eaten up! 🤣

If you only want to try the SD basic endpoints, you may use:

```bash
cfcreator serve --focus sd.base
```

And if you only want to try the SD anime endpoints, you may use:

```bash
cfcreator serve --focus sd.anime
```

More usages could be found by:

```bash
cfcreator serve --help
```

## Docker

### Prepare

```bash
export TAG_NAME=cfcreator
git clone https://github.com/carefree0910/carefree-creator.git
cd carefree-creator
```

### Build

```bash
docker build -t $TAG_NAME .
```

If your internet environment lands in China, it might be faster to build with `Dockerfile.cn`:

```bash
docker build -t $TAG_NAME -f Dockerfile.cn .
```

### Run

```bash
docker run --gpus all --rm -p 8123:8123 $TAG_NAME:latest
```


# Q&A

### Where are my creations stored?

They are currently stored on my poor cloud server, and I'm planning to support storing them on your local machines!

### How do I save / load my project?

We will perform an auto-save everytime you make some modifications, and will perform a period saving every minute, to the `localStorage` of your browser. However, I have to admit that they are not as reliable as it should be, so you can download the whole project to your own machines:

![download-project](https://user-images.githubusercontent.com/15677328/234450141-0f5674e8-1cc0-47d9-bbe5-2292d8d3e293.jpg)

This will download a `.noli` file, which contains all the information you need to fully reconstruct the current draw board. You can then import these `.noli` files later with the `Import Project` menu option (right above the `Download Project` option).

### How can I contribute to `carefree-creator`?

`carefree-creator` is a FastAPI-based service, and I've already made some abstractions so it should be fairly easy to implement a new `Algorithm`.

The development guide is on our [TODO](#todo) list, but here are some brief introductions that might help:

0. the `cfcreator/txt2img.py` file is a good reference.
1. create a new file under the `cfcreator` directory, and in this file:
   1. define the endpoint of your service.
   2. `register` an `Algorithm`, which should contain an `initialize` method and a `run` method.
2. go to `cfcreator/__init__.py` file and import your newly implemented modules here.

### How can I get my own models interactable on the **WebUI**?

> Related issue: [#8](https://github.com/carefree0910/carefree-creator/issues/8).

As long as we open sourced the **WebUI** you can implement your own UIs, but for now you can contribute to this `carefree-creator` repo and then ask me to do the UI jobs for you (yes, you can be my boss 😆).

> You'll need to use you local server to use your own models!

#### Handy way

1. Place your checkpoints in the `cfcreator/apis/models` folder.
2. Toggle the `Use Local Model` switch.
3. Setup `version` & `model`, then press the `Switch to Local Model` button.

> Detailed introductions can be found in the [Custom Checkpoints](#custom-checkpoints) section!

#### Advanced way

I haven't documented these stuffs yet, but here are some brief guides:

1. The local APIs are exposed from [here](https://github.com/carefree0910/carefree-creator/blob/5c1ea3fb7514d17472caa7f07d135d8e43498136/cfcreator/apis/interface.py#L349) on.
> ↑ You can ignore this if you just want to change the existing models, instead of introducing new models / endpoints / features!
2. The APIs are implemented in [txt2img.py](https://github.com/carefree0910/carefree-creator/blob/dev/cfcreator/txt2img.py) and [img2img.py](https://github.com/carefree0910/carefree-creator/blob/dev/cfcreator/img2img.py).
3. I'm currently using my own library ([carefree-learn](https://github.com/carefree0910/carefree-learn)) to implement the APIs, but you can re-implement the APIs with whatever you want! Take the basic `text2img` feature as an example:

    a. Rewrite the [`initialize`](https://github.com/carefree0910/carefree-creator/blob/63ff1778175a7ee9bfa19b6955f1eae95398547a/cfcreator/txt2img.py#L41) method, where you can initialize your models.
    b. Rewrite the [`run`](https://github.com/carefree0910/carefree-creator/blob/63ff1778175a7ee9bfa19b6955f1eae95398547a/cfcreator/txt2img.py#L44) method, where you need to generate the output (image) based on the input (the `Txt2ImgSDModel`, which contains almost all the necessary arguments)

Once all the modifications are done (on your own fork / a PR to a new branch of this project), you can modify the `Install carefree-creator` section in the Google Colab, and change this line:

```bash
!git clone https://github.com/carefree0910/carefree-creator.git
```

into the corresponding git-clone-url, so the Colab will install your own customized version and serve it!

Feel free to create issues if you encountered any trouble! 😆

#### API Mappings

Here are the mappings between `endpoint` and `feature`:
- `txt2img_sd_endpoint` ↔ `Text to Image`, `Generate Cats`
- `txt2img_sd_inpainting_endpoint` ↔ `Erase & Replace`
- `txt2img_sd_outpainting_endpoint` ↔ `Outpainting`
- `img2img_sd_endpoint` ↔ `Image Translation`
- `img2img_sr_endpoint` ↔ `Super Resolution`
- `img2img_inpainting_endpoint` ↔ `Inpainting`
- `img2img_semantic2img_endpoint` ↔ `Landscape Synthesis`

And there are some features that depend on multiple endpoints:
- `Parameters to Image` ↔ `all endpoints`
- `Variation Generation` ↔ `sd endpoints`
- `Negative Prompt` ↔ `sd endpoints`

### Why no `GFPGAN`?

That's because I think generating real human faces might not be a good practice for `carefree-creator`, so currently I'm not going to develop tool chains around it. If you encountered some scenarios that truly need it, feel free to contact me and let me know!

### Is it FREE?

It will **ALWAYS** be **FREE** if:
- You are using [local deployment](#webui--local-deployment) (Recommended!).
- You are using my own poor cloud server.

For the second situation, if more and more people are using this project, you might be waiting longer and longer. You can inspect where the positions of your tasks are in the waiting queue here:

<img width="358" alt="pending-panel" src="https://user-images.githubusercontent.com/15677328/234450198-22ea6408-bf08-42bd-9ba3-811101ee2203.png">

The number after `pending` will be the position. If it is ridiculously large... Then you may try [local deployment](#webui--local-deployment), or some business will go on (accounts, charges for dedicated cloud servers, etc) 🤣.

> As long as this project is not as famous as those crazy websites, even my poor cloud server should be able to handle the requests, so you can consider it to be FREE in most cases (Not to mention you can always use [local deployment](#webui--local-deployment)) 😉.

### Do you like cats?

I **LOVE** cats. They are soooooo **CUTE**.

### What about dogs?

Dogs are cute as well, but I got bitten when I was young so...

### Why did you build this project?

I've been a big fan of Touhou since 10 years ago, and one of my biggest dreams is to make an epic Touhou fan game.

It wouldn't be possible because I can hardly draw anything (🤣), but now with Stable Diffusion everything is hopeful again.

So the initial reason of building this project is simple: I want to provide a tool that can empower anyone, who is suffering from acquiring game materials, the ability to create ones on their own. That's why we put pretty much attention on the [Variation Generation](#generate-variations) feature, since this is very important for creating a vivid character.

> Stable Diffusion gives me some confidence, and Waifu Diffusion further convinced my determination. Many thanks to these great open source prjects!!!

And as the development goes on, I figure out that this tool has more potential: It could be the '**Operation System**' of the AI generation world! The **models/algorithms** serve as the `softwares`, and your **creations** serve as the `files`. You can always **review/edit** your `files` with the `softwares`, as well as **sharing/importing** them.

In the future, the `softwares` should be easy to **implement/publish/install/uninstall**, and the `files` should be able to store at **cloud/local machine** (currently they are all on cloud, or, on my poor cloud server 🤣).

This will further break the wall between the academic world and the non-academic world. The Hugging Face Space is doing a good job now, but there are still three pain points:

- Its interaction is usable, but still quite restricted.
- The results are generated one after another, we cannot review/edit the results that are generated 5 minutes ago.
- The service is deployed at their own servers, so you have to wait if their servers are busy / not GPU accelerated.

And now, with the ability to do **local deployment**, along with the fantastic **infinite draw board** as the **WebUI**, these pain points will all be solved. Not to mention with some inference technique (such as the `ZeRO` from `deepspeed`), it is possible to deploy huge, huge models even on your laptop, so don't worry about the capability of this system - everything will be possible!

### How is this different from other WebUIs?

> Related issue: [#11](https://github.com/carefree0910/carefree-creator/issues/11).

I think the main difference is that this project:

1. separates the frontend and the backend, so you can either make your own frontend, or focus on developing the backend and 'requires' the frontend from me.
2. provides an easier, smoother, and more 'integrated' way for users to enjoy multiple AI magics together. The extremely popular automatic1111 repo is great, and can somehow do the tricks, but in general it is sort of a one-pass-generation-tool, and the workflow is linear. This project on the other hand has a non-linear workflow, and gives you more freedom to combine various techniques and create something that a single AI model can hardly achieve.
3. can integrate many other techniques as well. Here's my future plan: I'm going to integrate natural language generation, music generation, video generation... Into this project, so you can make something really cool with and only with AI 😆!

### Will there be a Discord Community?

**UPDATE**: [Here](https://github.com/carefree0910/carefree-creator/issues/6)'s the related issue!

Unfortunately I'm not familiar with Discord, so if someone can help me build it I will be really appreciated!

### What is `Nolibox`???

`Nolibox` is a startup company where I'm currently working for. Although I have to put the logo everywhere, this project is rather independent and will not be restricted 😉.


# Known Issues

- Undo / Redo in the header toolbar will be messed up when it comes to the 'brushing' mode and 'landscape' mode.
- If you opened two or more tabs of this `creator`, your savings will be messed up because your data is not saved in the cloud, but in the `localStorage` of your browser.
- If you delete an inpainting mask and then undo the deletion, you cannot see the preview image of the inpainting mask anymore until you set another Node as inpainting mask and then switch it back.


# TODO

- [x] Erase & Replace
- [x] Handy way to use custom checkpoints
- [x] Textual Inversion
- [ ] User Guide
- [ ] Development Guide
- [ ] Other AI generation Techniques
  - [ ] Natural Language Generation (NLG)
  - [ ] Music Generation
  - [ ] Video Generation
- [ ] Better Outpainting Techniques
- [ ] And much more...


# Credits

- [Stable Diffusion](https://github.com/CompVis/stable-diffusion), the foundation of various generation methods.
- [Stable Diffusion from runwayml](https://github.com/runwayml/stable-diffusion), the adopted SD-inpainting method.
- [Waifu Diffusion](https://github.com/harubaru/waifu-diffusion), the anime-finetuned version of Stable Diffusion.
- [Real ESRGAN](https://github.com/xinntao/Real-ESRGAN), the adopted Super Resolution methods.
- [Latent Diffusion](https://github.com/CompVis/latent-diffusion), the adopted Inpainting & Landscape Synthesis method.
- [carefree-learn](https://github.com/carefree0910/carefree-learn), the code base that has re-implemented all the models above and provided clean and handy APIs.
- And You! Thank you for watching!

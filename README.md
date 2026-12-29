# Lil-Gen

Can a single learned word help Stable Diffusion depict the temple landscape of Bagan, Myanmar? Lil-Gen explores this question using **textual inversion** and a collection of photographs of Bagan.

[Open the generation notebook in Colab](https://colab.research.google.com/github/Billy1437/Lil-Gen-Text-To-Image-Generator/blob/main/train_model.ipynb) · [Training notebook](./sd_textual_inversion_training.ipynb) · [Project report](./Lil%20Gen.pdf)

## Four views of Bagan

![Four generated views of Bagan with red brick temples, mist and warm light](./docs/bagan-grid.jpg)

These four images come from the saved output of [the generation notebook](./train_model.ipynb). The prompt describes old temples at sunrise. The notebook requests two batches of two images at 50 inference steps and guidance scale 7. The saved prompt uses the word `bagan` without angle brackets, so these images alone cannot establish the effect of the learned token.

## How the model learns

The training notebook adds `<bagan>` to the tokenizer and initializes its embedding from the word `landscape`. It pairs photos with prompt templates containing the new token. The encoder maps each photo into latent space, noise is added, and the U-Net predicts the denoising target. Gradients update the new embedding while the VAE, U-Net and the rest of the text encoder stay fixed.

| Setting | Training configuration |
| --- | --- |
| Base checkpoint | `runwayml/stable-diffusion-v1-5` |
| Concept | `<bagan>` in object mode |
| Image preparation | Square resize, random horizontal flips, no center crop |
| Training budget | Up to 400 steps, batch size 4 |
| Learning rate | 0.0005 before batch and device scaling |
| Precision | FP16 |

The training images come from a user-supplied directory on Google Drive. The repository includes the notebooks and report. To retrain, provide your own image directory and replace the example Drive path.

## Try a prompt

1. Open [the Colab notebook](https://colab.research.google.com/github/Billy1437/Lil-Gen-Text-To-Image-Generator/blob/main/train_model.ipynb) and select a GPU runtime.
2. Run the setup and pipeline cells. Check access to the base checkpoint and the configured embedding, `sd-concepts-library/latest-bagan`. If either is unavailable, supply a compatible SD 1.5 checkpoint and the embedding exported by the training notebook.
3. Confirm the token in the loaded embedding, then try `a photo of <bagan> at dawn, mist rising between brick temples`. Start with one image per batch on a smaller GPU.
4. Use the final Gradio cells to experiment with prompt wording, guidance and sampling steps.

## Evaluation

[Evaluation_Check.ipynb](./Evaluation_Check.ipynb) explores image–text alignment using CLIP ViT-B/16. Its saved run uses Stable Diffusion 1.4 and filenames as prompts. Generation ran out of GPU memory before scoring, so there is no verified CLIP score for the learned concept.

A controlled comparison would keep SD 1.5, the seed and sampling settings fixed and compare the same prompts with `Bagan` and `<bagan>`. Generate one image at a time, score both sets against the same natural-language descriptions, and inspect temple shapes and placement against held-out photographs.

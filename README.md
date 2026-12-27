# Radiology Captioning with Llama 3.2 Vision

Fine-tunes Llama 3.2 11B Vision to describe medical images, using LoRA on a free Colab GPU. The notebook shows a sample of what the model writes before and after training.

> A learning project. The captions must not be used for diagnosis.

## The run in this repository

| | |
| --- | --- |
| Base model | `unsloth/Llama-3.2-11B-Vision-Instruct`, loaded in 4-bit |
| Data | `unsloth/Radiology_mini`, 1,978 images with captions |
| Method | LoRA on the vision and language layers, 67M trainable parameters |
| Training | 30 steps, effective batch size 8, learning rate 2e-4 |
| Hardware | Tesla T4, 15.7 minutes, 10.7 GB peak memory |

The notebook prints one sample before training and one after, on different images. The first is long general commentary and the second is a short caption in the style of the dataset. The 30 steps cover about an eighth of the data once, so this shows that the pipeline works. It is not a measure of accuracy.

## Run it

Open [`notebooks/radiology_finetune.ipynb`](notebooks/radiology_finetune.ipynb) in Google Colab, choose a T4 GPU and run the cells in order. For a local machine with an NVIDIA GPU and at least 12 GB of memory:

```bash
git clone https://github.com/Swetanshu575/project-intel-ai.git
cd project-intel-ai
pip install -r requirements.txt jupyter
jupyter notebook notebooks/radiology_finetune.ipynb
```

The last cell saves the LoRA adapter to `lora_model/`. Set `HF_REPO` and `HF_TOKEN` if you want to publish the merged model.

## Next steps

- Hold out part of the data and score captions with BLEU, ROUGE and a review by someone with clinical training.
- Train for at least one full epoch.

## Credits

The notebook follows [Unsloth's](https://github.com/unslothai/unsloth) vision fine-tuning example and a tutorial by Mervin Praison.

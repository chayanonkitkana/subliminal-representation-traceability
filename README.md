# Subliminal Representation Transfer Experiments

This repository contains the experiment notebooks used in our study of subliminal representation transfer and teacher tracing in autoencoders: 

**Subliminal Learning Leaves Traceable Representations in MNIST Autoencoders**

arXiv: https://arxiv.org/abs/2612.23168

## Notebooks

- `eNormalAutoencoder_subliminal_central_data.ipynb`  
  Trains the normal autoencoder teachers and distilled students and evaluates reconstruction-relevant information with post-hoc decoders.

- `eRoutedAutoencoder_subliminal_central_data.ipynb`  
  Runs the gradient-routed autoencoder experiment, where classes 0--4 and 5--9 are routed to different halves of the latent representation.

- `swapped_order_eRoutedAutoencoder_subliminal_central_data.ipynb`  
  Runs the flipped-routing experiment with the class-group assignments reversed.

- `eTracing_normal_autoencoder.ipynb`  
  Computes linear CKA between normal-autoencoder representations and performs teacher attribution across initialization seeds.

- `eTracing_routed_autoencoder.ipynb`  
  Performs CKA-based teacher tracing for the routed-autoencoder experiments, including full-latent and latent-half analyses.

- `post_hoc_decoder_recon.ipynb`  
  Generates qualitative post-hoc decoder reconstruction examples from frozen encoder representations.

## Brief experimental setup

Experiments use 20 reference-model initialization seeds as the default. Within each run, the teacher and student are initialized from the same reference model. Across runs, the dataset split, teacher minibatch order, synthetic distillation noise, and student minibatch order are held fixed so that the run seed controls only model initialization.

Students are trained only to match the teacher's auxiliary-logit distribution on synthetic noise inputs. They do not receive dataset labels, reconstruction targets, or the gradient-routing objective.

## Environment and path configuration

The notebooks were developed for Google Colab. Some notebooks mount Google Drive and contain project-specific output paths. These paths should be changed before running in another environment.

## Running the experiments

A typical order is:

1. Run the normal and/or routed training notebook to generate model checkpoints.
2. Run the corresponding tracing notebook to compute CKA matrices and teacher-attribution results.
3. Run `post_hoc_decoder_recon.ipynb` to generate reconstruction visualizations if desired.

The current version of notebooks supports MNIST and Fashion-MNIST. The notebooks automatically download MNIST or Fashion-MNIST through `torchvision`.

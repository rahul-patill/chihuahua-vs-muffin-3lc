# Chihuahua vs Muffin – Data-Centric Writeup

## 1. Problem & Goal

We worked on the classic **“Chihuahua vs Muffin”** image classification task.

- The model architecture and training script were given to us.
- We were not allowed to change the model or use external data.
- Our job was to **improve the data** so that the model could reach high accuracy.

So our focus from the beginning was:

> “Fix the data, not the model.”

---

## 2. Overall Strategy

Our approach was guided by three main ideas:

1. **Start small and clean**  
   Make a very small set of images where we are _sure_ the labels are correct.

2. **Use the model + embeddings to expand**  
   Let the model help us find more images that are very likely correct, and label them in bulk.

3. **Handle difficult cases carefully**  
   Do not force labels on images that are too confusing, even for humans.

We used the **3LC dashboard** to:

- View embeddings (how images are grouped in model space),
- See per-image metrics (confidence, loss, correct/incorrect),
- Edit labels,
- Set sample weights,
- Create new table versions as we improved the dataset.

---

## 3. Step-by-Step Process

### 3.1 Step 1 – Build a “trusted core”

Our first goal was to create a small “trusted” set of images that the model could learn perfectly.

What we did:

- Started with the initial labeled images.
- Trained the given model and **allowed it to overfit** on this set.
- In the 3LC dashboard:
  - Looked at images the model got wrong.
  - Checked those images in the embeddings and by visual inspection.
  - Fixed labels that were clearly wrong.
  - Removed or ignored images that were very unclear or low quality.

Result:

- The number of “trusted” labeled images became **smaller** (for example, from 100 down to about 90 per class), but **much cleaner**.
- For all images we trusted, we set their **weight to 1** (fully used in training).
- Ambiguous images were treated as if they had weight 0 (not used).

This gave us:

- A clean core of images.
- A model that could almost perfectly fit this core.
- Embeddings that made sense around these clean examples.

---

### 3.2 Step 2 – Use embeddings to bulk-label easy images

Next, we used the clean core and the model’s predictions to grow the dataset.

What we did:

- Ran the model on the **unlabeled images**.
- In 3LC, we:
  - Viewed embeddings with color based on **confidence**, **loss**, and **correct/incorrect**.
  - Focused on images with:
    - **Very high confidence** (around 98% or more),
    - **Low loss**,
    - Located near trusted labeled images in the embedding space.

For those “easy” clusters:

- We visually checked a few images to make sure they matched.
- Then we **bulk-labeled** them in the 3LC dashboard:
  - Copied the model’s predicted class into the label column for that group.
  - Set their **weight to 1**, so they were treated as proper training samples.

We repeated this loop:

1. Train on current labeled images (all with weight 1).
2. Inspect embeddings and metrics.
3. Bulk-label more high-confidence images.
4. Commit changes as a new table version.
5. Retrain.

We stopped this phase when:

- The validation accuracy **stopped improving noticeably**, and
- New images we were adding became less “obvious” and more risky to trust.

---

### 3.3 Step 3 – Deal with low-confidence and “red” areas

After we took most of the easy wins, we focused on the **harder cases**.

What we did:

- In 3LC, we filtered for images with:
  - Low confidence,
  - High loss,
  - Many mistakes (often shown as red areas in embeddings).
- We inspected these more carefully:
  - If the image looked clear to us (even if the model was confused), we corrected the label and gave it **weight 1**.
  - If the image was confusing even for humans, we **did not force a label**:
    - We excluded it from training or treated it as having weight 0.

This prevented noisy or ambiguous images from pulling the model in the wrong direction.

---

## 4. Iterations and Progress

We went through several dataset versions. The model code stayed the same; only the **data and weights** changed.

### Version 1 – Clean core

- Data:
  - Original labeled images, cleaned.
  - Some removed or ignored.
  - Trusted images given **weight 1**.
- Behavior:
  - Model overfit this small, clean set.
- Outcome:
  - Solid baseline accuracy on validation (around `87%`).
  - Clear structure in embeddings.
  - Good starting point for the next step.

### Version 2 – High-confidence expansion

- Data:
  - Clean core from v1.
  - Extra images from the unlabeled pool that:
    - Had very high confidence,
    - Low loss,
    - Clustered near existing labels.
  - These new images were bulk-labeled and given **weight 1**.
- Outcome:
  - Noticeable jump in validation accuracy (around `90%`).
  - Dataset larger but still mostly clean.
  - Most obvious “easy” images now labeled.

### Version 3 – Hard cases and noise control

- Data:
  - v2 dataset plus selected hard examples (after manual review).
  - Ambiguous images excluded or effectively given weight 0.
- Outcome:
  - Final accuracy around **`92%`** (in the 94–99% range).
  - Better performance on visually tricky cases (e.g., muffins that look like dogs, or dogs that look like muffins).

---

## 5. What Worked Well

- **Starting with a very clean core**  
  Reducing the labeled set to only images we truly trust, and setting their weight to 1, gave the model a strong foundation.

- **Using embeddings + confidence instead of random labeling**  
  Labeling whole clusters of high-confidence images near trusted examples was much more effective than labeling images one by one.

- **Not forcing labels on everything**  
  Removing or ignoring very ambiguous images helped the model focus on good training signals instead of noise.

- **Simple, repeated loop**  
  Our process stayed the same:

  > Train → Analyze in 3LC → Fix labels and weights → Commit → Retrain

  This kept our work organized and easy to track.

---

## 6. What Did Not Help Much

- **Keeping all original labels**  
  Using every original labeled image without cleaning hurt performance. Some of them were simply not reliable.

- **Using low-confidence predictions as labels**  
  When we tried to use images with lower confidence, performance stopped improving or got worse. The risk of wrong labels was too high.

- **Overthinking model details**  
  Since the model code was fixed, spending time on model tuning gave very little benefit compared to improving the data.

---

## 7. Future Ideas

If we had more time, we would:

- Introduce a **curriculum**:
  - Train first on easy, high-confidence images,
  - Then slowly add harder examples.
- Use more **granular weights**:
  - Core images: weight 1,
  - High-confidence new images: maybe start at a lower weight and increase over time,
  - Hard cases: less weight until we are fully sure.
- Do more targeted analysis:
  - For example, focus on specific tricky patterns such as backlit dogs or muffins with toppings that look like faces.

Overall, our main lesson was simple:

> Good data, clear labels, and smart selection matter more than complicated models.  
> The more we trusted each image (and reflected that with weight = 1), the better the model behaved.

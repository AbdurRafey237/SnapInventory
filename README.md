# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Name:** Abdur Rafey
- **CMS ID:** 481971
- **Subject:** Applications of Information and Communication Technologies
- **Live app:** https://snapinventory-abdurrafey.streamlit.app/

### Confidence threshold experiment

1. **Using the Office equipment sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
   When I choose a low threshold of 0.3, the model detects more objects (16). But, this includes smaller or even partially covered objects, hence a higher count. On the other hand, when I choose a high threshold of 0.80, the model drops uncertain predictions, and the item count lowers as it includes big, clear objects only (which there are none of, so 0 detected). 0.45 is the highest threshold for which it detects any objects, detecting 1 here and 0 for a threshold >= 0.5. 

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
   The confidence filtering function controls this and by comparing, against my confidence threshold (.8 is 80%), each detection's confidence score, discarding detections with scores less than what I set.

3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
   I found that setting it too low and too high causes what in C.V. are called false positives and false negatives respectively, causing the practical problems overcounting and missed stock (undercounting) respectively.

### Screenshots

**Default view (Office equipment, minimum confidence 0.35):** 10 objects in 5 categories.

![Default view at 0.35](docs/screenshots/app-default.png)

**Minimum confidence 0.30:** 16 objects in 8 categories.

![Office equipment at 0.30](docs/screenshots/threshold-030.png)

**Minimum confidence 0.45:** 1 object (tv), the highest setting that still detects anything.

![Office equipment at 0.45](docs/screenshots/threshold-045.png)

**Minimum confidence 0.80:** 0 objects.

![Office equipment at 0.80](docs/screenshots/threshold-080.png)

**Spotlight categories (chair only):** 3 chairs.

![Spotlight on chair](docs/screenshots/spotlight-chair.png)

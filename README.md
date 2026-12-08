# How a Heart Moves After a Heart Attack
A small beginner project using real heart MRI scans

## Why I made this
Last year my father had a heart attack. It came without any warning. At the hospital, doctors found a blocked artery and placed a stent.

After that, I wanted to understand one simple thing. How does a heart that has had a heart attack move differently from a healthy heart? I wanted to see it myself, on the kind of MRI scans that hospitals already take. So I made this small project.

## What I used
- **Data:** the public ACDC dataset (Automated Cardiac Diagnosis Challenge, 2017). It has heart MRI scans from a hospital in France, with outlines of the heart drawn by an expert.
- **Patients:** 40 in total. 20 with a normal heart and 20 who had a heart attack.
- **Tools:** Python and Google Colab (nibabel, NumPy, pandas, Matplotlib, scikit-learn).

The MRI data is not in this repository. You can download it from the official ACDC website.

## What I did
**1. Looked at the heart.** I opened the MRI and the expert outline to see the heart muscle and the blood inside the main pumping chamber (the left ventricle).

![One heart slice and its outline](figure_example_slice.png)

**2. Measured how much blood the heart pumps.** Each MRI is a stack of flat 2D slices. I counted the blood pixels in every slice and multiplied by the size of one pixel to get a 3D volume. I did this when the heart was relaxed and when it was squeezed. From this I calculated the ejection fraction, which is the percentage of blood the heart pushes out in one beat.

![Ejection fraction](figure_EF.png)

**3. Measured how much the heart wall thickens.** When a healthy heart squeezes, its muscle wall gets thicker everywhere. I measured the wall thickness in 6 regions around the heart, when relaxed and when squeezed. A region that does not get thicker is a region where the muscle is not working.

![Weakest region](figure_thickening.png)

**4. Compared a normal heart with a heart attack heart.** I picked the most typical patient from each group, not the most extreme one.

![Normal vs heart attack](figure_regions.png)

**5. Tested if wall thickening alone can tell the two groups apart.** I used logistic regression with only the two thickening numbers. I did not use ejection fraction for this, because it was partly used to put patients into their groups.

## What I found

| | Normal heart | After heart attack |
|---|---|---|
| Blood volume when relaxed | 130.1 mL | 172.2 mL |
| Blood volume when squeezed | 51.7 mL | 119.3 mL |
| Ejection fraction | 60.3 % | 31.0 % |
| Average wall thickening | 75.8 % | 28.1 % |
| Wall thickening in the weakest region | 52.2 % | -5.5 % |

- Hearts after a heart attack were bigger and pushed out about half as much blood in each beat.
- In normal hearts, every region of the wall got thicker. Even the weakest region thickened by about 52 %.
- After a heart attack, the weakest region did not get thicker at all. This shows where the muscle was damaged.
- Using only wall thickening, the model put all 40 patients in the right group (5-fold cross-validation).

## What this project cannot do
This is a basic project, and it has clear limits.
- **The heart moves up and down when it beats.** I used the same slice when relaxed and squeezed, but it may not show exactly the same part of the heart. Fixing this needs 3D tracking of the heart.
- **It only measures thickening.** It cannot measure how the muscle stretches along its length or how it twists.
- **The 6 regions are simple.** They are not the official medical heart segments, so I cannot say which artery was blocked.
- **It is a small dataset.** 40 patients from two very different groups. The 100 % result shows a strong pattern in this data. It is not a medical test.
- In the figure, I coloured a region red when it thickened less than 20 %. This is my own simple choice, not a medical rule.

## What I want to learn next
I want to learn how to follow the same part of the heart muscle in 3D through the whole heartbeat, and to measure how it stretches, contracts and twists from routine MRI and ultrasound scans. My hope is that one day these measurements can warn doctors about a weakening heart earlier.

## How to run it
1. Download the ACDC data and put the patient folders in your Google Drive.
2. Open `ACDC_Heart_Motion.ipynb` in Google Colab.
3. Change the `DATA` path to your folder and run the cells in order.

## Files
| File | What it is |
|---|---|
| `ACDC_Heart_Motion.ipynb` | All the code |
| `results_EF.csv` | Volumes and ejection fraction for each patient |
| `results_thickening.csv` | Wall thickening for each patient and region |
| `figure_*.png` | The pictures in this README |

## Reference
O. Bernard et al., "Deep Learning Techniques for Automatic MRI Cardiac Multi-Structures Segmentation and Diagnosis: Is the Problem Solved?", IEEE Transactions on Medical Imaging, 2018.

## Author
Muhammad Uzair Abdul Rauf Kapadia, Biomedical Engineering graduate, Salim Habib University, Karachi

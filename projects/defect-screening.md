[← Hai Dong · Selected projects](https://github.com/haitdong)

# Computer vision for photomask defect screening

**Question:** Can a model flag a target defect without overwhelming engineers with false alarms?

I built a prototype that takes inspection images from TIFF files and flags candidates for review. The engineering decision was how much trust to place in the model's predictions.

## How I evaluated it

| Step | Why it mattered |
| --- | --- |
| Trace every image to its source TIFF | A reviewer can follow a prediction back to the original inspection. |
| Extract features with a frozen DINOv2 vision transformer | I could compare classifiers using the same image representation without retraining the entire network. |
| Keep each TIFF in a single cross-validation fold | Related images from one source stay together, reducing the risk of a misleading evaluation. |
| Measure target recall and false alarms together | Finding more targets helps only if the extra review work is manageable. |

## What the result changed

The screener found many target examples, but it also flagged too many other images to support automatic classification. I kept the model in a review role: it proposes candidates, and an engineer makes the final call.

[Explore inspection analytics](https://github.com/haitdong/photomask-inspection-fpsr) · [Maintenance planning](maintenance-planning.md)

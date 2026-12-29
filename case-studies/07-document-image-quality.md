# Preserving text from scanned spreads to OCR columns

A visually neat crop can still sever a digit or detach a name from its phone number. I separated page preparation, column geometry and quality scoring so each failure can be reproduced at the stage that caused it.

## Architecture

![07-document-image-quality — Architecture](../docs/diagrams/07-document-image-quality-1.png)

[Open full-size diagram](../docs/diagrams/07-document-image-quality-1.png) · [Mermaid source](../docs/diagrams/07-document-image-quality-1.mmd)

## Page geometry comes first

The first pipeline separates facing pages, deskews the printed region and supports optional side-ad and banner removal. QA compares page proportions and edge noise. A narrow page can indicate a bad split, so the original sheet remains the reference when a column later appears clipped.

## A boundary is a path

The next pipeline uses proposed layout boxes as a starting point. It follows low-ink seams, uses printed separators where available and checks the resulting grid. A blank vertical band inside a listing can resemble a gap between columns. The split-field guard protects the relationship between names and phone numbers. Rectifying between curved boundaries handles distortion a rectangular crop would preserve.

## Keep scoring independent

The cut manifest links each crop to its geometry. A separate service scores the saved images for border damage, split fields, lost text and severed glyphs. The decision includes a category and reason, so a reviewer can inspect the relevant region. Mapping crops back onto the page helps identify content left between them.

**Regression protocol.** Freeze a reviewed set with a dark gutter, narrow margins and curved boundaries. Change the scoring rule and rerun on identical crops. Then change geometry with scoring held fixed. Compare flagged images and preserved text independently. These are image preparation checks. OCR accuracy needs its own transcription ground truth.

[Back to all case studies](../README.md)

Computational Vision Project

This repository contains a computer vision pipeline built with **OpenCV**, **NumPy**, and **Matplotlib** that covers the end-to-end workflow from local feature extraction to homography estimation and panoramic image stitching.

Pipeline Components

* SIFT Keypoint Detection and 128-D Descriptor Extraction: Detects scale- and rotation-invariant keypoints across input images, computes 128-dimensional descriptors, reports keypoint counts and descriptor dimensions, and renders rich keypoint visualizations.
* SIFT Feature Matching and Lowe's Ratio Filtering Across Image Pairs:Resizes image pairs, extracts SIFT descriptors, performs k-NN matching with `BFMatcher`, and filters candidate correspondences using Lowe's ratio test.
* RANSAC Homography Estimation and Inlier/Outlier Visualization: Estimates planar homography matrices with RANSAC, quantifies inlier/outlier ratios and accuracy percentages, and compares raw matches against filtered inliers side by side.
* Center-Referenced Panorama Stitching with SIFT, RANSAC, and Perspective Warping: Aligns left and right views relative to a central reference frame, computes bounding canvas dimensions with a translation matrix, warps images into a shared coordinate space, guards against oversized outputs, and composites the final panorama.

Technical Notes

* Input & Path Consistency: Image resizing scales, filename casing (`img1.jpg` vs. `img1.JPG`), shared `pairs_to_check` definitions, and `base_dir` / `scale_percent` definitions should be standardized across scripts before running them standalone.
* Compositing Behavior: Direct mask assignment in the stitching step overwrites overlapping regions in order (`left`, `right`, `center`) without multi-band or feather blending.

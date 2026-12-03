# Map Lock

Map Lock localises a GoPro 360 video in a LiDAR HD map, frame by frame. The output is a smooth, map-aligned camera trajectory (position and orientation).

> The code is being cleaned up and will be released later.

## Demo

[![Map Lock demo]([https://img.youtube.com/vi/3fzix1JabgU/maxresdefault.jpg)](https://www.youtube.com/watch?v=3fzix1JabgU&t=74s](https://youtu.be/Zgb7WhrxH7A))

## Pipeline

![pipeline](docs/pipeline.png)

1. **Inputs**: the GoPro video is cropped to a front pinhole image (RGB Img). The HD map is projected at the GPS / predicted pose into a LiDAR intensity image (Intensity Img), so the two images share nearly the same viewpoint for cross-modal matching.
2. **MatchAnything (ROMA)**: finds correspondences between the camera image and the LiDAR intensity image. Every LiDAR pixel maps to a 3D map point, which turns the matches into 2D–3D correspondences.
3. **Octree-based pair selection**: following ORB-SLAM2's `DistributeOctTree`, a quadtree spreads the matches evenly over the image and keeps the most confident pair in each cell. This keeps RANSAC stable when the matches cluster in one region.
4. **EPnP + RANSAC**: estimates a single-frame camera pose as the initial value for the optimisation. A pose too far from the prediction is rejected.
5. **Sliding window optimisation**: combines the matches with a GPS / gyroscope motion prior and jointly optimises the poses of the most recent frames, giving the final trajectory.

## Sliding Window Optimisation

![sliding window BA](docs/sliding_window_ba.png)

Each frame is a camera pose node. When a new frame arrives, only the last N frames in the window are optimised (N = 5 in the figure).

| Factor | Description |
|---|---|
| Reprojection | Up to 300 2D–3D matches per frame; reprojection error of the map points with a Cauchy robust kernel |
| Motion prior | Relative rotation and translation (dR, dp) between consecutive frames, from the smoothed GPS + gyroscope trajectory |
| GPS | Horizontal position of each frame, σ = 10 m, Cauchy; only prevents global drift |
| Anchor | The frame that leaves the window is marginalised and anchors the window, keeping consecutive windows consistent |

A frame's pose is final once it leaves the window, so results are produced online (fixed-lag smoother).

## Highlights

- **Map re-rendered at the predicted pose**: each frame's pose is predicted from the previous estimate plus the motion prior, and the LiDAR image is rendered there. The two images then share the same viewpoint, which improves matching.
- **Prediction-guided match filtering**: only matches that project close to their predicted position are kept. This removes mismatches on repeated texture such as dashed lane markings.
- **Evenly spread matches**: quadtree selection keeps PnP from being dominated by a dense cluster of matches.
- **Failure recovery**: after repeated PnP rejections the gate is widened; if needed, the chain re-initialises from the nearest map scan.

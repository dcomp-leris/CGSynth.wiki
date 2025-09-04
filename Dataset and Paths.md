# Dataset and Paths

## Layout
- `server/<Game>/0001.png ...`: canonical frame sources
- `reference_pcaps/`: reference MP4 (e.g., 1600x900)
- Outputs: `output_pcaps/`, `output_frames/`, `output_videos/`
- Syncs: `server/syncs/`, `player/syncs/`

## Conventions
- Frame names `%04d.png` or `frame_000001.jpg` depending on tool
- Maintain resolution consistency (e.g., 1600x900) for fair metric comparisons
- Use separate virtual environments per major component to avoid dependency clashes

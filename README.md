# BodyMaps PanTS search and viewer

A web interface for searching and viewing CT scans and organ segmentations in the [PanTS dataset](https://github.com/MrGiovanni/PanTS). The viewer now runs as part of the [BodyMaps site](https://bodymaps.wse.jhu.edu/) at Johns Hopkins University.

You can search by case ID or keyword, filter by tumor status, sex, and age, and sort by scan quality, voxel spacing, or age. Each scan opens in axial, sagittal, coronal, and 3D views.

I built it with a collaborator in the Computational Cognition, Vision, and Learning group in 2025.

## Structure

| Folder | Contents |
|---|---|
| `PanTS-Demo/` | Front end: React, TypeScript, and Vite, with Niivue and Cornerstone for the CT views |
| `flask-server/` | Back end: Flask API that serves CT volumes and merged label maps |

## Setup

### Back end

```bash
cd flask-server
pip install -r requirements.txt
```

Create `flask-server/.env` with the path to your copy of PanTS:

```
PANTS_PATH=/path/to/PanTS
```

```bash
python app.py
```

### Front end

```bash
cd PanTS-Demo
npm install
npm run dev
```

`PanTS-Demo/.env` points to the back end at `http://127.0.0.1:5001`. The viewer opens at http://localhost:5173.

## Notes

- The back end reads a local copy of PanTS or downloads cases from Hugging Face.
- Label maps stored as floats are converted to uint8 so that Niivue can display them.
- CT volumes and segmentation files are not included in this repository.

## License

MIT License

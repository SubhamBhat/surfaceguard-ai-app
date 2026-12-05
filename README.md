# SurfaceGuard AI – Streamlit app

Steel surface defect segmentation (4 defect classes) with a ConvNeXt-Base U-Net (IIT Madras BS DL & GenAI project, Kaggle public LB 0.75407).

- `app.py` – Streamlit app. Pick a sample or upload a 256x1600 steel strip image to see the predicted defect masks.
- The model checkpoint is downloaded on first run from https://huggingface.co/subhambhat2005/surfaceguard-convnext
- Run locally: `pip install -r requirements.txt` then `streamlit run app.py`

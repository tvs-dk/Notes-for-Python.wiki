This code can be used to zip a folder in Google Colab 
```python
import os
import zipfile

# Zip the output folder
with zipfile.ZipFile("zipped-folder-name.zip", "w", compression=zipfile.ZIP_DEFLATED) as zipf:
    for root, dirs, files in os.walk("name-of-folder-to-zip"):
        for file in files:
            zipf.write(os.path.join(root, file))
```
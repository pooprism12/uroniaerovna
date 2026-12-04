# Galaxy Classifier App 🌌

Welcome to the **Galaxy Classifier App**, a Streamlit application designed to classify galaxy images using advanced machine learning techniques. This tool analyzes FITS files to predict galaxy morphology and redshift, providing scientific insights into astronomical data.

## Features ✨

- **File Upload & Visualization**: Upload FITS files and preview galaxies with customizable stretch and colormap settings.
- **Morphological Analysis**: Leverage trained ML models to predict galaxy type (e.g., Elliptical, Spiral) and redshift.
- **Scientific Measurements**: Access detailed metrics such as Concentration, Asymmetry, Smoothness, and Sérsic Index.
- **Report Generation**: Generate and download comprehensive PDF reports of your analysis.
- **Interactive Guide**: Explore an informative guide on various galaxy types.
- **Customizable Settings**: Adjust display parameters for optimal visualization.

## Requirements 🛠️  

To run this application, ensure your environment meets the following prerequisites:

- **Python Version**: Python 3.8-3.11 (recommended for TensorFlow compatibility).
- **Libraries**: Install the following dependencies using pip:

  ```bash
  pip install streamlit astropy numpy matplotlib tensorflow scikit-image scipy fpdf
  ```

  ### Python libraries used:
  - `streamlit` (for the web app interface)
  - `astropy` (for handling FITS files)
  - `numpy` (for numerical operations)
  - `matplotlib` (for plotting and visualization)
  - `tensorflow` (for loading and running ML models)
  - `scikit-image` (for image preprocessing)
  - `scipy` (for scientific computations)
  - `fpdf` (for generating PDF reports)

### Built-in modules (no installation required)
The following Python standard library modules are also used:
  - `base64` (for encoding images)
  - `io` (for handling file streams)
  - `os` (for file system operations)
  - `tempfile` (for temporary files)
  - `pickle` (for loading saved models and scalers)


Ensure the `models` folder contains the pre-trained models (`galaxy_multi_input.keras`, `encoder_model.keras`, `classifier_model.pkl`, and scalers) in the same directory as `app.py`. Include sample galaxy images (`Galaxy1.png` to `Galaxy5.png`) and the background GIF (`_.gif`).

## Installation 🚀

1. Clone or download this repository.
2. Navigate to the project directory.
3. Install the required libraries as listed above.
4. Run the app with: `streamlit run app.py`

## Usage 📋

1. Launch the app in your browser via the Streamlit interface.
2. In the **IMAGE** tab: Upload a FITS file, preview the galaxy, and view metadata.
3. In the **ANALYSIS** tab: Run ML models to obtain predictions on redshift and morphology.
4. In the **SETTINGS** tab: Adjust image stretch (Linear, Log, Sqrt) and colormap (magma, inferno, etc.).
5. In the **GALAXY GUIDE** tab: Explore information on galaxy types.
6. Download a PDF report after analysis.

## Data Downloads 📦

The large data files are too big for the repository, so they are attached to the [v1.0 release](https://github.com/pooprism12/uronia-erovna/releases/tag/v1.0). Download them and place them in the `Urania Erovna Backend` folder.

| File | Size | SHA-256 |
|------|------|---------|
| [data.zip](https://github.com/pooprism12/uronia-erovna/releases/download/v1.0/data.zip) | 1.4 GB | `ee5baf0457b275948c67f75b26418a0fb74a1cd917a18ebc1b733aa5e476d730` |
| [processed_images.npy](https://github.com/pooprism12/uronia-erovna/releases/download/v1.0/processed_images.npy) | 156 MB | `912bd286929e6b0244695df35b0f99bd02f6c244ab96676d4f5194613a958279` |

To check a download is intact, run `shasum -a 256 <file>` and compare it with the hash above.

## Small note when running the Back-End

1. The backend MUST be ran through Google Colab since the configuration is set to its local storage
2. Once uploaded to Google Colab, upload the **data.zip** file to the local storage. This step takes approximately ~10 minutes. Do not try to run the code while it's still upload as it will corrupt the files in the local storage.
3. Optionally, if the user wants to skip the preprocessing method, included in the back-end folder are the preprocessed files labelled: 
      **processed_images.npy** , **processed_redshift.npy** , **processed_sersic.npy**
   If the user wants to proceed with this, comment out Cell #6 in the notebook.
4. After everything has been uploaded, run the whole notebook and training will take an approximate of 2 hours and 30 minutes.


## License 📄

This project is open-source. Refer to the license file for details.

## Acknowledgments 🙏

Thanks to the astronomical community for data and inspiration, as well as a personal acquaintance for his input. Powered by TensorFlow and Streamlit.
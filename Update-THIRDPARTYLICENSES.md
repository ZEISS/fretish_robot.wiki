# How to update `THIRDPARTYLICENSES`

Update the [FOSS disclosure statement](https://github.com/ZEISS/fretish_robot/blob/main/THIRDPARTYLICENSES) as follows:
1. Setup Python Virtual Environment just for notice file generation.
1. Install [pipdeptree](https://pypi.org/project/pipdeptree/) and [third_party_license_file_generator](https://pypi.org/project/third-party-license-file-generator/):
   ```
   pip install pipdeptree third_party_license_file_generator
   ```
1. Ensure fretish_robot is installed:
   ```
   pip install -e .
   ```
1. Generate `requirements.txt` using `pipdeptree -f`:
   ```
   pipdeptree -f
   ```
1. Remove requirements of pipdeptree, third_party_license_file_generator and setuptools from `requirements.txt` generated in step 3.
1. Run
   ```
   python3 -m third_party_license_file_generator -r <requirements.txt from step 3> -p <path to python binary from venv in step 1> -s ims-
   ```
1. Manually add version numbers from `requirements.txt` from step 3.
1. Delete generation notices added by third_party_license_file_generator.
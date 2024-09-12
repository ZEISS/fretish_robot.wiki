# How to update `THIRDPARTYLICENSES`

Update the [FOSS disclosure statement](https://github.com/ZEISS/fretish_robot/blob/main/THIRDPARTYLICENSES) as follows:
1. Setup Python Virtual Environment just for notice file generation.
2. Install [pipdeptree](https://pypi.org/project/pipdeptree/) and [third_party_license_file_generator](https://pypi.org/project/third-party-license-file-generator/).
3. Generate `requirements.txt` using `pipdeptree -f`.
4. Remove requirements of pipdeptree and third_party_license_file_generator from `requirements.txt` generated in step 3.
5. Run
   ```
   python -m third_party_license_file_generator -r <requirements.txt from step 3> -p <path to python binary from venv in step 1> -s ims-
   ```
6. Manually add version numbers from `requirements.txt` from step 3.
7. Delete generation notices added by third_party_license_file_generator.
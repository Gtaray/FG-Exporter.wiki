Below is a sample action that can be used to automate releasing modules. The action triggers when a tag is pushed to the repo. It exports the campaign to a mod file, creates a release with the pushed tag, and uploads the mod file to the release.

The action assumes that the repo is the campaign folder. Change the FGE parameters if this isn't the case.

If you are exporting multiple modules from the same campaign you can run the fge command multiple times with different configuration files, and then run the upload-release-asset multiple times; one for each exported module.

```yaml
name: Publish Modules
on:
  push:
    tags:
      - v*

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Download FGE
        run: curl https://github.com/Gtaray/FG-Exporter/releases/latest/download/fge-linux -o fge -L
      - run: chmod +x ./fge 
      - name: Build
        run: ./fge -i . -o . -t ./thumbnail.png -c ./module_config.json
      - name: Create Release
        id: create_release
        uses: actions/create-release@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tag_name: ${{ github.ref }}
          release_name: Release ${{ github.ref }}
          draft: false
          prerelease: false
      - name: Upload GM Module
        uses: actions/upload-release-asset@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          upload_url: ${{ steps.create_release.outputs.upload_url }}
          asset_path: ./Output_Module.mod
          asset_name: Output_Module.mod
          asset_content_type: application/zip
```
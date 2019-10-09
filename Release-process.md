# Release
Releases are automatically triggered via merge of pull request into develop branch using Google Cloud Build where images of adapters will be build automatically and published to 
* gcr.io/cloud-healthcare-containers/healthcare-api-dicom-dicomweb-adapter-import
* gcr.io/cloud-healthcare-containers/healthcare-api-dicom-dicomweb-adapter-export

Each image have label based on commit hash and version by [Semantic Versioning](https://semver.org/): major and minor part are taken from [gradle.build](https://github.com/GoogleCloudPlatform/healthcare-dicom-dicomweb-adapter/blob/master/import/build.gradle) [files](https://github.com/GoogleCloudPlatform/healthcare-dicom-dicomweb-adapter/blob/master/export/build.gradle) and patch version incremented automatically
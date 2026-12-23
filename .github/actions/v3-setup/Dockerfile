# The external tools of the v3 workflows in one image, so a run downloads nothing from GitHub releases, npm or
# dl.k8s.io. action.yml copies them out; the image itself never runs. The deploy-tools workflow pushes it to ECR,
# tagged with the hash of this file. linux/amd64 only, like ubuntu-latest.
FROM scratch

# CONVOX_CLI_VERSION in the product repo's shared/build/scripts/helpers/convox.mjs
ADD --chmod=755 --checksum=sha256:2bb77768239b4fee6a27d77626beaf9f022c1079b95d7d3dad98b9087837fcff \
  https://github.com/convox/convox/releases/download/3.26.1/convox-linux /bin/convox

# The rack's EKS minor version
ADD --chmod=755 --checksum=sha256:ce77dd448bc306a1dee7b5913fa805b2dd1d6039340b8032b17be1b1c0c79f4d \
  https://dl.k8s.io/release/v1.36.8/bin/linux/amd64/kubectl /bin/kubectl

# The deploy scripts' only npm dependency, at the version in the product repo's pnpm-lock.yaml. It has none itself.
ADD --unpack=true --checksum=sha256:20df3c1b6160372f02bd26176898c9b791690af4599573c99a04b2624a6aaab9 \
  https://registry.npmjs.org/zx/-/zx-8.8.5.tgz /zx/

# darling-IONetworkingFamily

## Upstream URL

https://github.com/apple-oss-distributions/IONetworkingFamily/tree/IONetworkingFamily-188

The tree is Apple's `IONetworkingFamily` at Apple's newest release,
`IONetworkingFamily-188` (2026-04-13).  It is `src/external/IONetworkingFamily` in
`darlinghq/darling`; the superproject does not build the kext, the submodule is vendored
source.

`IONetworkingFamily-151.40.1` was the revision this tree used to carry;
`IONetworkingFamily-151.40.1` -> `IONetworkingFamily-188` is Apple's whole delta (20 files,
+619/-521): `IOEthernetController.{cpp,h}`, `IOEthernetInterface.{cpp,h}`,
`IONetworkController.{cpp,h}`, `IONetworkInterface.{cpp,h}`, `IONetworkData.cpp`,
`IONetworkDebug.h`, `IONetworkMedium.h`, `IONetworkStack.cpp`, `IONetworkUserClient.cpp`,
`IOPacketQueue.{cpp,h}`, `IOKernelDebugger.cpp`, `build_osx`,
`config/IONetworkingFamily.exports` and the Xcode project; Apple deleted `kext.xcconfig`.

This README is Darling's own; everything else is Apple's, unmodified.

## Updating Source

When updating the source code, make sure to refer to the [`Updating Sources`](https://docs.darlinghq.org/contributing/updating-sources/index.html#updating-sources) section from the Darling Docs website. Additional details (if any) can be found in [`darling/notes/UPDATE_SOURCE.md`](darling/notes/UPDATE_SOURCE.md).

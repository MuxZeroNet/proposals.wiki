Author: MuxZeroNet  
Discussions to: Issue tracker  
Status: Draft  
Type: Informational  
Creation date: 25 Dec 2017  

## Abstract

This document gives essential advice for developers who create Web UI for or deliver Web content through their ZeroNet applications.

## Rationale

This proposal aims to document both historical and recent security incidents of the ZeroNet Web UI. Developers should learn from past incidents and prevent old security problems from recurring.

## Backward Compatibility

Suggested methods and workarounds should work in the latest stable Firefox release, latest Firefox ESR release, latest stable Tor Browser Bundle and the latest stable Chromium release. Using an outdated browser increases the risk of attacks.

The authors of this proposal do not consider Internet Explorer or Safari.

## Headers

1. Check the host header. If it looks "foreign," do not handle the request. (DNS rebinding attacks)
2. Check the referrer. (Cross-site scripting)
3. Check the origin. (Cross-site scripting)
4. Be careful with content types. SVG, PDF and SWF files may contain code that executes outside the sandboxed iframe. Do not let the browser render such files.

## References

Kosis, Tamas. "Important security fixes in version 0.5.6." _Twitter._ <https://twitter.com/HelloZeroNet/status/876914232616513536>

Kosis, Tamas. "New version: 0.5.7." _ZeroBlog._ \<zero://blog.zeronetwork.bit/?Post:114:New+version:+0.5.7>

## Copyright

This work is licensed under a Creative Commons Attribution 4.0 International License.
<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Wrynose: Build Failures with Shallow Git Fetching</span></h1>
Field | Details
-- | --
Issue ID | KI-001
Status | Open — verified workaround available
Affected release | [BSP release or commit]
Affected recipes | glibc, binutils-cross-aarch64
Tracking issue | [GitHub issue link]
Fixed in | Not yet confirmed

<h2><span>Symptoms</span></h2><p><span>Builds using the affected Wrynose configuration can fail for </span><code><span>glibc</span></code><span> and </span><code><span>binutils-cross-aarch64</span></code><span> when shallow Git fetching is enabled.</span></p><p><span>An attempt to disable shallow fetching with an ordinary override may produce this warning:</span></p><pre><code><span>Variable key BB_GIT_SHALLOW:pn-binutils-cross-${TARGET_ARCH} (1)
replaces original key BB_GIT_SHALLOW:pn-binutils-cross-aarch64 (0).</span></code></pre><h2><span>Configuration Details</span></h2><p><code><span>mirrors.bbclass</span></code><span> explicitly enables shallow fetching for these recipes. These assignments can overwrite ordinary settings in </span><code><span>conf/local.conf</span></code><span>. BitBake also expands </span><code><span>${TARGET_ARCH}</span></code><span>, which can replace an assignment using the literal architecture name.</span></p><p><span>This explains why the initial configuration override does not take effect. The underlying cause of the shallow-mode build failure remains under investigation.</span></p><h2><span>Workaround</span></h2><h3><span>1. Disable shallow fetching for the affected recipes</span></h3><p><span>Add the following to </span><code><span>conf/local.conf</span></code><span>, replacing any earlier workaround assignments for these recipes:</span></p><pre><code><span>BB_GIT_SHALLOW:pn-glibc:forcevariable = "0"
BB_GIT_SHALLOW:pn-binutils-cross-${TARGET_ARCH}:forcevariable = "0"</span></code></pre><h3><span>2. Verify the effective configuration</span></h3><p><span>Run:</span></p><pre><code><span>bitbake-getvar -r glibc BB_GIT_SHALLOW
bitbake-getvar -r binutils-cross-aarch64 BB_GIT_SHALLOW</span></code></pre><p><span>Both commands should show the resolved value:</span></p><pre><code><span>BB_GIT_SHALLOW="0"</span></code></pre><p><span>The environment dump may still contain underlying assignments with a value of </span><code><span>"1"</span></code><span>. Check the final resolved </span><code><span>BB_GIT_SHALLOW</span></code><span> value.</span></p><h3><span>3. Clean both recipes</span></h3><p><span>Run from the initialized Yocto build environment, with no other build using the same download directory:</span></p><pre><code><span>bitbake -c cleanall glibc
bitbake -c cleanall binutils-cross-aarch64</span></code></pre><p><span>These commands remove the recipes’ build output, local shared-state artifacts, and downloaded sources.</span></p><h3><span>4. Restart the build</span></h3><p><span>Rerun your original image build command. The required sources will be downloaded again.</span></p><h2><span>Verification Status</span></h2><p><span>Disabling shallow fetching with the </span><code><span>forcevariable</span></code><span> overrides was verified to resolve the issue on the reported build.</span></p><h2><span>Impact</span></h2><p><span>Full Git fetching can increase download size, download time, and disk usage for the affected recipes. Shallow-fetch settings for other recipes remain unchanged.</span></p></body></html><!--EndFragment-->
</body>
</html>
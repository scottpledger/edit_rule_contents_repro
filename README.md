This repo contains a minimum repro for an issue with `js_run_devserver`
where modifications to the `data` attribute get ignored.

## Steps to reproduce

1.  Clone this repo and check out the `main` branch.
1.  Run `bazel run //apps/testApp:dev`. Vite should launch successfully.
1.  Check out the `main-2` branch.
1.  Run `bazel run //apps/testApp:dev`. Vite will not launch successfully, producing an error like
    ```sh
    Retrying lstat for /private/var/tmp/_bazel_scott.pledger/90d2640d2b39ca9b655f207fb9f07c7b/execroot/_main/bazel-out/darwin_arm64-fastbuild/bin/apps/testApp/dev_/dev.runfiles/_main/apps/testApp/index.html in 100ms (2 attempts remaining)
    Retrying lstat for /private/var/tmp/_bazel_scott.pledger/90d2640d2b39ca9b655f207fb9f07c7b/execroot/_main/bazel-out/darwin_arm64-fastbuild/bin/apps/testApp/dev_/dev.runfiles/_main/apps/testApp/index.html in 200ms (1 attempts remaining)
    Failed lstat for /private/var/tmp/_bazel_scott.pledger/90d2640d2b39ca9b655f207fb9f07c7b/execroot/_main/bazel-out/darwin_arm64-fastbuild/bin/apps/testApp/dev_/dev.runfiles/_main/apps/testApp/index.html after all retries: ENOENT: no such file or directory, lstat '/private/var/tmp/_bazel_scott.pledger/90d2640d2b39ca9b655f207fb9f07c7b/execroot/_main/bazel-out/darwin_arm64-fastbuild/bin/apps/testApp/dev_/dev.runfiles/_main/apps/testApp/index.html'
    [Error: ENOENT: no such file or directory, lstat '/private/var/tmp/_bazel_scott.pledger/90d2640d2b39ca9b655f207fb9f07c7b/execroot/_main/bazel-out/darwin_arm64-fastbuild/bin/apps/testApp/dev_/dev.runfiles/_main/apps/testApp/index.html'] {
    errno: -2,
    code: 'ENOENT',
    syscall: 'lstat',
    path: '/private/var/tmp/_bazel_scott.pledger/90d2640d2b39ca9b655f207fb9f07c7b/execroot/_main/bazel-out/darwin_arm64-fastbuild/bin/apps/testApp/dev_/dev.runfiles/_main/apps/testApp/index.html'
    }
    Trace
        at syncRecursive (file:///private/var/tmp/_bazel_scott.pledger/90d2640d2b39ca9b655f207fb9f07c7b/execroot/_main/bazel-out/darwin_arm64-fastbuild/bin/apps/testApp/dev_/dev.runfiles/aspect_rules_js+/js/private/js_run_devserver.mjs:284:17)
        at async file:///private/var/tmp/_bazel_scott.pledger/90d2640d2b39ca9b655f207fb9f07c7b/execroot/_main/bazel-out/darwin_arm64-fastbuild/bin/apps/testApp/dev_/dev.runfiles/aspect_rules_js+/js/private/js_run_devserver.mjs:386:24
        at async Promise.all (index 7)
        at async syncFiles (file:///private/var/tmp/_bazel_scott.pledger/90d2640d2b39ca9b655f207fb9f07c7b/execroot/_main/bazel-out/darwin_arm64-fastbuild/bin/apps/testApp/dev_/dev.runfiles/aspect_rules_js+/js/private/js_run_devserver.mjs:384:9)
        at async runIBazelProtocol (file:///private/var/tmp/_bazel_scott.pledger/90d2640d2b39ca9b655f207fb9f07c7b/execroot/_main/bazel-out/darwin_arm64-fastbuild/bin/apps/testApp/dev_/dev.runfiles/aspect_rules_js+/js/private/js_run_devserver.mjs:510:5)
        at async main (file:///private/var/tmp/_bazel_scott.pledger/90d2640d2b39ca9b655f207fb9f07c7b/execroot/_main/bazel-out/darwin_arm64-fastbuild/bin/apps/testApp/dev_/dev.runfiles/aspect_rules_js+/js/private/js_run_devserver.mjs:486:20)
        at async file:///private/var/tmp/_bazel_scott.pledger/90d2640d2b39ca9b655f207fb9f07c7b/execroot/_main/bazel-out/darwin_arm64-fastbuild/bin/apps/testApp/dev_/dev.runfiles/aspect_rules_js+/js/private/js_run_devserver.mjs:730:9
    Deleting js_run_devserver sandbox at /var/folders/7g/gxrsp73145d49660623gkyh00000gq/T/js_run_devserver-DCxVS8AslN3p...
    ```

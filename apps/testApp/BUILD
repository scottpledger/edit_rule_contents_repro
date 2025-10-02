
load("@aspect_rules_js//js:defs.bzl", "js_binary", "js_library", "js_run_binary", "js_run_devserver")
load("@npm//apps/testApp:vite/package_json.bzl", vite_bin = "bin")
load("@npm//:defs.bzl", "npm_link_all_packages")

npm_link_all_packages(
    name = "node_modules",
)

vite_bin.vite_binary(
    name = "vite_binary",
    fixed_args = ["-c", "vite.config.ts"],
)

js_run_devserver(
    name = "dev",
    tool = ":vite_binary",
    data = glob([
        "public/**/*",
        "src/**/*",
    ]) + [
        # "index.html",
        "tsconfig.app.json",
        "tsconfig.json",
        "tsconfig.node.json",
        "vite.config.ts",
        ":node_modules",
    ],
    args = ["dev"],
    chdir = package_name(),
    tags = ["manual", "ibazel_notify_changes"],
    grant_sandbox_write_permissions = True,
)
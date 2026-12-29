# github-action-dist-size-checker

# Summary

- compare size of the `dist/` folder (excluding source map files) with the error and warning limits defined in `package.json`. If dist/ size is bigger - show error and cancel workflow or show warning.
- works with mono-repositories (require each project's package.json to define its own limits)

## Usage

- in package.json define following object:

```json
"distSizeChecker": {
    "distFolder": "dist/",
    "warningLimit": "22 MB",
    "errorLimit": "25 MB"
}
```
where
||  |
| -------- | ------- |
**distFolder** | relative path to folder where assets are built (default `dist/`)
**warningLimit**| when size of assets in the `distFolder` exceeds this limit - github warning is produced. When this property is not specified, warning is produced when dist/ size is greater than or equal to 90% of errorLimit
**errorLimit**| when size of assets in the `distFolder` exceeds this limit - github error is produced

Both `errorLimit` and `warningLimit` need to be specified in megabytes `MB` or kilobytes `KB`.

The size is the sum of the file sizes in bytes (source maps excluded), reported in KB of 1024 bytes. It is not disk usage, so it does not change with the filesystem. The action needs GNU `du` (Linux runners).

- in your yaml workflow , after the build step:

```yaml
    - name: Check the bundle sizes
      uses: Kong/github-action-dist-size-checker@main
```

## Defined Warning Limit example

![image](https://github.com/Kong/github-action-dist-size-checker/assets/4562608/28e251d4-5c7d-4e82-96bc-d9b08ce16842)

## 90% of errorLimit example

![image](https://github.com/Kong/github-action-dist-size-checker/assets/4562608/b63e84d6-5f64-412e-93e4-7e4debf8174c)


## Error example

![image](https://github.com/Kong/github-action-dist-size-checker/assets/4562608/324a5c33-87af-45e1-98da-9d7fef0882ba)

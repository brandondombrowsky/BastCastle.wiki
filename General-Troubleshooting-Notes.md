
### Docker Configuration Layout
- use `script: !include_dir_list scripts/` to include all scripts in the `scripts/` directory
- include `script default: !include scripts.yaml` to include the default script file
  - still figuring out how to change default configuration
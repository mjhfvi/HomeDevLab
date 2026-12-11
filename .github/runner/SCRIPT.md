# Self-hosted runner setup

## Add new self-hosted runner

### Create a folder

```bash
mkdir actions-runner && cd actions-runner# Download the latest runner package
curl -o actions-runner-linux-x64-2.338.2.tar.gz -L https://github.com/actions/runner/releases/download/v2.338.2/actions-runner-linux-x64-2.338.2.tar.gz
echo "baebf204307bac6193480852732f0aba2ae97b6c5597c244f4d5558390147c40  actions-runner-linux-x64-2.338.2.tar.gz" | shasum -a 256 -c
tar xzf ./actions-runner-linux-x64-2.338.2.tar.gz
```

### Create the runner and start the configuration experience

```bash
./config.sh --url https://github.com/${{ REPOSITORY_NAME }}$/${ PROJECT_NAME }$ --token ${{ TOKEN }} # Copied!# Last step, run it!
./run.sh
```

### Use this YAML in your workflow file for each job

runs-on: self-hosted

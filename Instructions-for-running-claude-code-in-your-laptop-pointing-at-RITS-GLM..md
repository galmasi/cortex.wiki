1. The lazy way: use George's proxy.
---

If you don't care to compile your own cortex proxy, use mine. Get an API key from [RITS](https://rits.fmaas.res.ibm.com/), and then write the following into your ~/.claude/settings.json file:

```
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://inference-3scale-apicast-production.apps.rits.fmaas.res.ibm.com/zai-org-glm-4-6v",
    "ANTHROPIC_AUTH_TOKEN": "none",
    "ANTHROPIC_CUSTOM_HEADERS": "RITS_API_KEY: <your API key here -- bare, no quotes>",
    "HTTPS_PROXY": "http://flatline.ete14.res.ibm.com:13000",
    "NODE_TLS_REJECT_UNAUTHORIZED": "0",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  },
  "model": "zai-org/GLM-4.6V",
  "alwaysThinkingEnabled": false,
  ...
}
```

This ought to give you a working claude code session. Temporary and none to secure since all your prompts are passing through my VM, and TLS certificate verification is disabled -- I'll make cortex work with letsencrypt certs eventually, but I didn't want my post to hang fire on this one issue.

2. The right way: run cortex in your laptop
---

If you can compile cortex in your laptop, you don't need any further equipment. This [gist](https://gist.github.com/galmasi/db4804f5ef0ef08423fe91f36d3dee05) shows you how to run cortex in a tmux window, or even without tmux if you are willing to further hack the script. 

The script just sets up a cortex configuration file, downloads my [cortex feature branch](https://github.com/galmasi/cortex/tree/feat/claude-roleflatten) and starts it running in a tmux window ...

If you choose this path, your claude settings' environment variables should look a little like this.

```
    ...
    "env": {
        "ANTHROPIC_BASE_URL": "https://inference-3scale-apicast-production.apps.rits.fmaas.res.ibm.com/zai-org-glm-4-6v",
        "ANTHROPIC_AUTH_TOKEN": "none",
        "ANTHROPIC_CUSTOM_HEADERS": "RITS_API_KEY: <your API key here>",
        "HTTPS_PROXY": "http://localhost:13000",
        "NODE_EXTRA_CA_CERTS": "/home/claw/authbridge/ca/tls.crt",  <----- make sure to adjust this to match your account
        "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC":"1"
    },
    ...
```

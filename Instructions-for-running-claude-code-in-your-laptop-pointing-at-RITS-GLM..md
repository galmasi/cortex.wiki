## Intro

This is a short set of instructions to make an unmodified claude code agent run against a self-run unmodified LLM server running z.ai's GLM. The complication this writeup is meant to solve is that claude code uses more roles by default than GLM is prepared to accept, and I use cortex to rewrite request bodies and "flatten" roles to use only "user" and "assistant".

Note that most LLM providers (like OpenRouter) already provide the service that my cortex hack does, so cortex will not be necessary to run claude against e.g. litellm or openrouter.

The actual instructions refer to LLM servers that do not resolve outside IBM, but they are still usable to outsiders who run their own LLM servers. 

## The lazy way: use George's proxy.

If you don't care to compile your own cortex proxy, use mine (as long as you are on the IBM intranet, that is). Get an API key from [RITS](https://rits.fmaas.res.ibm.com/), and then use it to write a new ~/.claude/settings.json file (I shouldn't have to say this, but back the old one up, obviously).

```
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://inference-3scale-apicast-production.apps.rits.fmaas.res.ibm.com/zai-org-glm-4-6v",
    "ANTHROPIC_AUTH_TOKEN": "none",
    "ANTHROPIC_CUSTOM_HEADERS": "RITS_API_KEY: <your API key here>",  <----- change this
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

## Run cortex in your laptop

If you can compile cortex in your laptop, you don't need any further equipment. This [gist](https://gist.github.com/galmasi/db4804f5ef0ef08423fe91f36d3dee05) shows you how to run cortex in a tmux window, or even without tmux if you are willing to further hack the script. 

The script just sets up a cortex configuration file, downloads my [cortex feature branch](https://github.com/galmasi/cortex/tree/feat/claude-roleflatten) and starts it running in a tmux window ...

If you choose this path, your claude settings should look a little like this. If you are not on the IBM intranet and use someone else's LLM, `RITS_API_KEY` will not apply to you, but you can update the `ANTHROPIC_AUTH_TOKEN` instead.

```
{
   "env": {
      "ANTHROPIC_BASE_URL": "https://inference-3scale-apicast-production.apps.rits.fmaas.res.ibm.com/zai-org-glm-4-6v",
      "ANTHROPIC_AUTH_TOKEN": "none",
      "ANTHROPIC_CUSTOM_HEADERS": "RITS_API_KEY: <your API key here>", <----- change this
      "HTTPS_PROXY": "http://localhost:13000",
      "NODE_EXTRA_CA_CERTS": "/home/claw/authbridge/ca/tls.crt",  <----- make sure to adjust this to match your account
      "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC":"1"
   },
    ...
}
```

# 本地部署步骤
## 1. 先安装 ollma
```shell
# https://ollama.com/download/windows
irm https://ollama.com/install.ps1 | iex
```
## 2. 再安装 qwen coder cli
```shell
irm https://qwen-code-assets.oss-cn-hangzhou.aliyuncs.com/installation/install-qwen-standalone.ps1 | iex
```
## 3. 再去魔塔下载模型, gguf版是windows的量化模型
```shell
# https://www.modelscope.cn/
# 例如: https://www.modelscope.cn/models/unsloth/Qwen4-35B-A3B-GGUF
```
## 4. 下载后, 同目录创建 Modelfile 文件(不带后缀)
```shell
FROM ./Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf
FROM ./Qwen4-35B-A3B-UD-Q4_K_M-00002-of-00002.gguf

PARAMETER num_ctx 32768
PARAMETER temperature 0.7
PARAMETER top_p 0.8
# 然后 powershell 进入目录 
# ollama create qwen4-35b-a3b -f .\Modelfile
# ollama list
```

## 5. 配置 qwen coder setting模板, C:\Users\BYDylan\.qwen\settings.json, 然后进入idea安装 QwenMate 插件即可, 会扫描到
```json
{
  "$version": 4,
  "ui": {
    "autoModeAcknowledged": true
  },
  "env": {
    "OLLAMA_API_KEY": "ollama",
    "QWENCLOUD_TOKEN_PLAN_API_KEY": "sk-sp-xxxx"
  },
  "modelProviders": {
    "openai": [
      {
        "id": "qwen4-35b-a3b",
        "name": "Qwen4 35B A3B Q4 Local",
        "envKey": "OLLAMA_API_KEY",
        "baseUrl": "http://localhost:11434/v1",
        "generationConfig": {
          "timeout": 300000,
          "streamIdleTimeoutMs": 600000,
          "maxRetries": 1,
          "contextWindowSize": 32768,
          "samplingParams": {
            "temperature": 0.5,
            "top_p": 0.8,
            "max_tokens": 16384
          }
        }
      },
      {
        "id": "qwen3.5-9b",
        "name": "Qwen3 9B Q5 Local",
        "envKey": "OLLAMA_API_KEY",
        "baseUrl": "http://localhost:11434/v1",
        "generationConfig": {
          "timeout": 300000,
          "streamIdleTimeoutMs": 600000,
          "maxRetries": 1,
          "contextWindowSize": 65536,
          "samplingParams": {
            "temperature": 0.5,
            "top_p": 0.8,
            "max_tokens": 16384
          }
        }
      },
      {
        "id": "qwen3.8-max",
        "name": "Qwen3.8 Max (Token Plan)",
        "envKey": "QWENCLOUD_TOKEN_PLAN_API_KEY",
        "baseUrl": "https://token-plan.maas.qianwenaiapi.com/compatible-mode/v1"
      },
      {
        "id": "qwen4-max",
        "name": "Qwen4 Max (Token Plan)",
        "envKey": "QWENCLOUD_TOKEN_PLAN_API_KEY",
        "baseUrl": "https://token-plan.maas.qianwenaiapi.com/compatible-mode/v1"
      },
      {
        "id": "glm-5.4",
        "name": "GLM-5.4 (Token Plan)",
        "envKey": "QWENCLOUD_TOKEN_PLAN_API_KEY",
        "baseUrl": "https://token-plan.maas.qianwenaiapi.com/compatible-mode/v1"
      },
      {
        "id": "deepseek-v4.1-flash-1017",
        "name": "DeepSeek V4.1 Flash (Token Plan)",
        "envKey": "QWENCLOUD_TOKEN_PLAN_API_KEY",
        "baseUrl": "https://token-plan.maas.qianwenaiapi.com/compatible-mode/v1"
      }
    ]
  },
  "security": {
    "auth": {
      "selectedType": "openai"
    }
  },
  "model": {
    "name": "qwen4-max"
  },
  "permissions": {
    "allow": [
      "Bash(python *)"
    ]
  }
}
```
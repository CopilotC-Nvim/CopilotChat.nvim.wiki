You can configure external providers by adding one to `providers` table when calling `.setup()`.

## [Ollama](https://ollama.com/)

```lua
{
    ollama = {
        prepare_input = require('CopilotChat.config.providers').copilot.prepare_input,
        prepare_output = require('CopilotChat.config.providers').copilot.prepare_output,

        get_models = function(headers)
            local response, err = require('CopilotChat.utils').curl_get('http://localhost:11434/v1/models', {
                headers = headers,
                json_response = true,
            })

            if err then
                error(err)
            end

            return vim.tbl_map(function(model)
                return {
                    id = model.id,
                    name = model.id,
                }
            end, response.body.data)
        end,

        embed = function(inputs, headers)
            local response, err = require('CopilotChat.utils').curl_post('http://localhost:11434/v1/embeddings', {
                headers = headers,
                json_request = true,
                json_response = true,
                body = {
                    input = inputs,
                    model = 'all-minilm',
                },
            })

            if err then
                error(err)
            end

            return response.body.data
        end,

        get_url = function()
            return 'http://localhost:11434/v1/chat/completions'
        end,
    }
}
```

## [LM Studio](https://lmstudio.ai/)

```lua
{
    lmstudio = {
        prepare_input = require('CopilotChat.config.providers').copilot.prepare_input,
        prepare_output = require('CopilotChat.config.providers').copilot.prepare_output,

        get_models = function(headers)
            local response, err = require('CopilotChat.utils').curl_get('http://localhost:1234/v1/models', {
                headers = headers,
                json_response = true
            })

            if err then
                error(err)
            end

            return vim.tbl_map(function(model)
                return {
                    id = model.id,
                    name = model.id,
                }
            end, response.body.data)
        end,

        embed = function(inputs, headers)
            local response, err = require('CopilotChat.utils').curl_post('http://localhost:1234/v1/embeddings', {
              headers = headers,
              json_request = true,
              json_response = true,
              body = {
                dimensions = 512,
                input = inputs,
                model = 'text-embedding-nomic-embed-text-v1.5',
              },
            })

            if err then
              error(err)
            end

            return response.body.data
        end,

        get_url = function()
            return 'http://localhost:1234/v1/chat/completions'
        end,
    },
}
```
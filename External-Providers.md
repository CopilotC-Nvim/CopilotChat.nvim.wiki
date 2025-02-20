You can configure external providers by adding one to `providers` table when calling `.setup()`.

## [Ollama](https://ollama.com/)

```lua
{
    ollama = {
        embed = 'copilot_embeddings',

        prepare_input = require('CopilotChat.config.providers').copilot.prepare_input,
        prepare_output = require('CopilotChat.config.providers').copilot.prepare_output,

        get_models = function(headers)
            local response, err = require('CopilotChat.utils').curl_get('http://localhost:11434/api/tags', {
                headers = headers,
                json_response = true
            })

            if err then
                error(err)
            end

            local models = {}
            for _, model in ipairs(response.body.models) do
                table.insert(models, {
                    id = model.name,
                    name = model.name,
                })
            end
            return models
        end,

        get_url = function()
            return 'http://localhost:11434/api/chat'
        end,
    },
}
```

## [LM Studio](https://lmstudio.ai/)

```lua
{
    lmstudio = {
        embed = 'copilot_embeddings',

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

            local models = {}
            for _, model in ipairs(response.body.data) do
                table.insert(models, {
                    id = model.id,
                    name = model.id,
                })
            end
            return models
        end,

        get_url = function()
            return 'http://localhost:1234/v1/chat/completions'
        end,
    },
}
```
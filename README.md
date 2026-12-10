# Schema Engine

a planned engine that takes model API settings, a prompt, a file or data supplied directly, and an output schema. it returns a structured response that conforms to the schema.

## motivation

many AI apps repeat the same workflow: prepare input, call a model API, and validate the response against a schema. Schema Engine puts that workflow in one place. to use it for a new task, supply the prompt, the data, and the schema for the result you want.

## planned behavior

1. use the supplied API settings to connect to a model.
2. send the prompt and the contents of the file or the supplied data to the model.
3. validate the model response against the output schema and return the structured result.

for example, provide a chat log, a prompt asking for a summary and action items, and a schema with a `summary` string and an `action_items` list. the engine returns a result with those fields for the app to use.

## structure

- [`src/engine.py`](src/engine.py) is a placeholder for the engine.

[MIT license](LICENSE)

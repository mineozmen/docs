# Model Training

Use this helper to post-train language models.

### LLM Post-training (Tuner)

Runs a multi-step post-training pipeline on open models with Hugging Face TRL. Each entry in `model.data.steps[]` runs one method. Each step starts from the previous step's output, so you can configure CPT → SFT → DPO as one pipeline.

The tuner supports LoRA/PEFT, custom reward functions, acceptance thresholds, remote copies of step outputs, and Hugging Face Hub pushes. It merges LoRA weights before saving when configured. Its model definition follows Rierino's TensorFlow model-training shape.

Training is long-running. Run the tuner as a Job. For the common `args` wrapper and `connections` format, see [..](../ "mention").

Each step:

1. Loads the configured model or the previous output.
2. Applies optional LoRA, loads data, trains, and evaluates.
3. Checks `acceptance`, then saves, archives, and copies accepted output to its remote path.

A step that fails acceptance is not saved. The next step starts from the last accepted output.

#### Methods

| Method (`training.method`) | Built-in class | Required columns (after `column_mapping`)   | Use                                           |
| -------------------------- | -------------- | ------------------------------------------- | --------------------------------------------- |
| `cpt`                      | `CPTTuner`     | `text`                                      | Continued pretraining on a raw domain corpus. |
| `sft`                      | `SFTTuner`     | `prompt`, `completion` (or `messages`)      | Instruction tuning.                           |
| `dpo`                      | `DPOTuner`     | `prompt`, `chosen`, `rejected`              | Preference-pair training.                     |
| `kto`                      | `KTOTuner`     | `prompt`, `completion`, `label` (bool)      | Thumbs-up or thumbs-down feedback.            |
| `ppo`                      | `PPOTuner`     | `prompt` (+ `rewardModel`)                  | Reinforcement learning with a reward model.   |
| `grpo`                     | `GRPOTuner`    | `prompt` (+ `rewardFuncs` or `rewardModel`) | Reinforcement learning with reward functions. |
| `reward`                   | `RewardTuner`  | `chosen`, `rejected`                        | Reward-model training.                        |

| Method | Preference pairs | Reward model | Reward functions | Reference model       |
| ------ | ---------------- | ------------ | ---------------- | --------------------- |
| DPO    | Required         | —            | —                | Created automatically |
| Reward | Required         | —            | —                | —                     |
| PPO    | —                | Required     | —                | Created automatically |
| GRPO   | —                | Optional     | Optional         | —                     |
| KTO    | —                | —            | —                | Created automatically |

#### Model definition (`args.model`)

| Field                         | Description                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------- |
| `id`                          | Model ID.                                                                         |
| `data.name`, `data.version`   | Display name and version.                                                         |
| `data.status`                 | Set to `"A"` to run the model. Any other value skips it.                          |
| `data.root`, `data.directory` | Remote location for step outputs. `directory` defaults to `{id}_{version}`.       |
| `data.steps[]`                | Step definitions: `{id, identifier, root, parameters: {training, optimization}}`. |

Other `args` keys are `connections`, `modelFS`, `workPath`, and `logPath`. `modelFS` prefixes remote paths. `workPath` is the local working folder, and `logPath` stores TensorBoard logs.

#### `parameters.training`

| Parameter                                                      | Type             | Default                             | Description                                                                                                                                       |
| -------------------------------------------------------------- | ---------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `method`                                                       | string           | `"sft"`                             | Selects `cpt`, `sft`, `dpo`, `kto`, `ppo`, `grpo`, or `reward`.                                                                                   |
| `class` / `package`                                            | string           | from `method` / `rierino_llm.tuner` | Selects a custom tuner class and package. Use these only for custom tuners.                                                                       |
| `model`                                                        | string           | previous step's output              | Accepts a Hugging Face ID or path. It is required on the first step.                                                                              |
| `modelParams` / `tokenizerParams`                              | dict             | `{}`                                | Passes loading options to the model or tokenizer. For example, use `{"torch_dtype": "bfloat16"}`.                                                 |
| `inputs`                                                       | dict             | —                                   | Selects a dataset source: `hub_id`, `records`, `base64Data`, or `path` with `connection`.                                                         |
| `dataset`                                                      | dict             | `{}`                                | Configures `format`, `split`, `eval_path`, `eval_split`, `column_mapping`, and `load_kwargs`. `column_mapping` uses `{expected: column_in_file}`. |
| `batchSize`, `epochs`, `learningRate`, `gradAccum`, `maxSteps` | integer / number | `1`, `1`, trainer default, `1`, —   | Configures the training run. `maxSteps` limits the total steps when set.                                                                          |
| `validationRatio`                                              | float            | `0`                                 | Sets the held-out share when no evaluation dataset is provided.                                                                                   |
| `methodParams`                                                 | dict             | `{}`                                | Passes method options. Examples include `{"beta": 0.1}` for DPO and `{"num_generations": 4}` for GRPO.                                            |
| `peft`                                                         | dict             | —                                   | Configures LoRA. For example, use `{"r": 16, "lora_alpha": 32, "target_modules": "all-linear"}`.                                                  |
| `refModel`, `rewardModel`, `rewardFuncs`                       | string / list    | —                                   | Sets the reference model, reward model, and dotted import paths for reward functions.                                                             |
| `checkpoint`                                                   | bool             | `false`                             | Resumes from the latest checkpoint when `true`.                                                                                                   |
| `acceptance`                                                   | dict             | `{}`                                | Defines per-metric `{min, max}` thresholds. A failing step is not saved.                                                                          |
| `samples`                                                      | list             | —                                   | Lists prompts to test-generate after saving.                                                                                                      |
| `args`                                                         | dict             | `{}`                                | Passes extra Hugging Face `TrainingArguments`.                                                                                                    |

`path` accepts a comma-separated list of shards or a local glob such as `corpus/*.parquet`. List remote shards explicitly.

#### `parameters.optimization`

| Parameter    | Type   | Default            | Description                                      |
| ------------ | ------ | ------------------ | ------------------------------------------------ |
| `merge`      | bool   | `true` with `peft` | Merges LoRA into the base weights before saving. |
| `push`       | bool   | `false`            | Pushes the saved model to the Hugging Face Hub.  |
| `hubModelId` | string | —                  | Names the Hub repository when `push` is enabled. |

#### Output

The response contains `model`, the definition's name, and `steps[]`. Each step result contains `{step, accepted, output_dir, remote_path, hub_model_id, metrics}`.

{% openapi-operation spec="py-llm" path="/api/request/rierino_llm.tuner/TuneProcess" method="post" %}
[OpenAPI py-llm](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/16b0f0f003f22b39e67b87d92aee18a1a62ec2539e952316df22a5861e36e73c.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=0cc7c3f440ca5fd44ab53362d4a69dfe%2F20261206%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261206T170912Z&X-Amz-Expires=172800&X-Amz-Signature=28f9c3a17c72035c0a1b8fcaf65f5226d62653d45fc871cf12d445a1965ba3fd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

#### Examples

##### SFT → DPO with LoRA

DPO starts from the SFT output automatically.

```json
{
  "args": {
    "connections": [{ "name": "s3-data", "type": "s3" }],
    "model": {
      "id": "qwen-tuned",
      "data": {
        "version": "1",
        "status": "A",
        "root": "rierino-models",
        "steps": [
          {
            "id": "sft",
            "parameters": {
              "training": {
                "method": "sft",
                "model": "Qwen/Qwen2.5-0.5B",
                "inputs": {"path": "data/sft.jsonl", "connection": "s3-data"},
                "batchSize": 4,
                "epochs": 1,
                "learningRate": 2e-5,
                "peft": {"r": 16, "lora_alpha": 32, "target_modules": "all-linear"}
              },
              "optimization": {"merge": true}
            }
          },
          {
            "id": "dpo",
            "parameters": {
              "training": {
                "method": "dpo",
                "inputs": {"hub_id": "trl-lib/ultrafeedback_binarized"},
                "methodParams": {"beta": 0.1, "max_length": 1024},
                "peft": {"r": 16, "lora_alpha": 32, "target_modules": "all-linear"}
              },
              "optimization": {"merge": true, "push": true, "hubModelId": "myorg/qwen-dpo"}
            }
          }
        ]
      }
    }
  }
}
```

##### GRPO with reward functions

```json
{
  "args": {
    "model": {
      "id": "example-grpo",
      "data": {
        "status": "A",
        "steps": [{
          "id": "grpo",
          "parameters": {
            "training": {
              "method": "grpo",
              "model": "Qwen/Qwen2.5-0.5B-Instruct",
              "inputs": {"hub_id": "openai/gsm8k"},
              "rewardFuncs": ["rewards.answer_match", "rewards.format_reward"],
              "methodParams": {"num_generations": 4},
              "acceptance": {"reward": {"min": 0.5}}
            }
          }
        }]
      }
    }
  }
}
```

A reward function receives `prompts` and `completions`. It returns a list of floats.

##### KTO with column remapping

```json
{
  "args": {
    "connections": [{ "name": "s3-data", "type": "s3" }],
    "model": {
      "id": "example-kto",
      "data": {
        "status": "A",
        "steps": [{
          "id": "kto",
          "parameters": {
            "training": {
              "method": "kto",
              "model": "Qwen/Qwen2.5-0.5B-Instruct",
              "inputs": {"path": "feedback.csv", "connection": "s3-data"},
              "dataset": {
                "column_mapping": {
                  "prompt": "question",
                  "completion": "answer",
                  "label": "is_good"
                }
              }
            }
          }
        }]
      }
    }
  }
}
```

#### Continued pretraining (CPT) tips

{% hint style="info" %}
* Split long files into pages or sections, with one `{"text": ...}` row per JSONL line. Do not place a whole file in one row.
* Keep `methodParams.packing: true` to pack rows into full-length blocks without padding or truncation. Set `max_seq_length` to the target context length.
* With LoRA, add `"modules_to_save": ["embed_tokens", "lm_head"]` to `peft` so domain vocabulary can adapt.
* Shard large corpora across files.
{% endhint %}

#### Custom tuners

Create a class that extends `rierino_llm.tuner.LLMTuner.LLMTuner`. Implement `buildTrainer(...)` to return a TRL trainer, then set `training.class` and `training.package` on the step. The base class handles model loading, datasets, evaluation, acceptance, saving, and LoRA merging.

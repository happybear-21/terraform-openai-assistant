# Terraform OpenAI Assistant

`terraform-assistant` leverages OpenAI’s ChatGPT to intelligently assist with Terraform HCL (HashiCorp Configuration Language) files. This tool streamlines infrastructure provisioning and management by providing an interactive assistant that helps create, modify, and apply Terraform manifests using advanced language model capabilities.

---

## Features

* Generate Terraform templates from natural language prompts.
* Initialize Terraform providers and configurations.
* Interactive confirmation before applying changes.
* Support for multiple OpenAI and Azure OpenAI models.
* Customizable temperature for creative or deterministic outputs.
* Easily configurable working directory and Terraform executable path.

---

## Prerequisites

Before using `terraform-assistant`, obtain an API key from one of the following:

* [OpenAI](https://platform.openai.com/overview)
* [Azure OpenAI Service](https://aka.ms/azure-openai)

---

## Setup

### Environment Variables

Set the following environment variables depending on your platform:

**Unix/Linux/macOS:**

```bash
export OPENAI_API_KEY=<your_openai_api_key>
export OPENAI_DEPLOYMENT_NAME=<your_deployment_or_model_name>  # Default: "gpt-3.5-turbo"
```

**Windows (Command Prompt):**

```cmd
set OPENAI_API_KEY=<your_openai_api_key>
set OPENAI_DEPLOYMENT_NAME=<your_deployment_or_model_name>  # Default: "gpt-3.5-turbo"
```

For Azure OpenAI Service, also set:

```bash
export AZURE_OPENAI_ENDPOINT=https://<your-azure-openai-endpoint>.openai.azure.com
```

**Note:**
If `AZURE_OPENAI_ENDPOINT` is set, the tool will use Azure OpenAI Service; otherwise, it defaults to OpenAI API.

---

## Supported Models

* `code-davinci-002`
* `text-davinci-003`
* `gpt-3.5-turbo-0301` *(Azure deployment must be named `gpt-35-turbo-0301`)*
* `gpt-3.5-turbo`
* `gpt-35-turbo-0301`
* `gpt-4-0314`
* `gpt-4-32k-0314`

---

## Usage

```bash
go run main.go <command> [flags] <prompt>
```

### Common Flags and Environment Variables

| Flag                     | Env Variable           | Description                                                      | Default   |
| ------------------------ | ---------------------- | ---------------------------------------------------------------- | --------- |
| `--require-confirmation` | `REQUIRE_CONFIRMATION` | Prompt for user confirmation before applying Terraform manifests | `true`    |
| `--temperature`          | `TEMPERATURE`          | Controls creativity of the generated output (0 to 1)             | `0`       |
| `--working-dir`          | `WORKING_DIR`          | Path to the Terraform project directory                          | (current) |
| `--exec-dir`             | `EXEC_DIR`             | Path to Terraform executable                                     | (system)  |

---

## Examples

### Create Terraform Template

Generate a micro EC2 instance with Ubuntu 20.04 and custom name:

```bash
go run main.go "create micro ec2 ubuntu image 20.04 with name hello-future"
```

Example interactive output:

```
🦄 Attempting to store the following template:

resource "aws_instance" "hello_future" {
  ami           = "ami-0f65671a86f061fcd"
  instance_type = "t2.micro"
  tags = {
    Name = "hello-future"
  }
}

? Would you like to apply this? [Reprompt/Apply/Don't Apply]:
> Apply
  Reprompt
  Don't Apply
```

### Initialize AWS Provider in Ohio Region

```bash
go run main.go init "create aws provider in ohio"
```

Example interactive output:

```
🦄 Attempting to apply the following template:

provider "aws" {
  region  = "us-east-2"
  alias   = "Ohio"
}

? Would you like to apply this? [Reprompt/Apply/Don't Apply]:
> Apply
  Reprompt
  Don't Apply
```

---

## Running Tests

Run the automated test suite to verify functionality:

```bash
go test ./...
```

# Demonstration: Azure Open AI \& AI Foundry Pricing

!!! note
    Please note the last updated date, as the values shown in the video might change over time due to price adjustments.

<details markdown="1">
<summary><b>List of References </b> (Click to expand)</summary>

- [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/)
- [Azure OpenAI Service pricing](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/openai-service/?msockid=38ec3806873362243e122ce086486339#pricing)
- [Plan to manage costs for Azure OpenAI Service](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/manage-costs)

</details>

<details markdown="1">
<summary><b>Table of Content </b> (Click to expand)</summary>

- [Pricing Models](#pricing-models)
- [Pay-As-You-Go Price Calculation](#pay-as-you-go-price-calculation)
- [PTUs and TPM relationship](#ptus-and-tpm-relationship)
- [Provisioned PTU Capacity Calculator](#provisioned-ptu-capacity-calculator)

</details>

## Pricing Models

Azure OpenAI Service supports different pricing models, including:

- Standard (On-Demand): Usage-based pricing; rates and meters depend on the model and deployment.
- Provisioned Throughput Units (PTUs): Provision capacity for a workload; estimate and benchmark capacity for the selected model. See [provisioned throughput](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/provisioned-throughput).
- Batch API: Asynchronous processing with pricing and availability that depend on the model and deployment. See [batch deployments](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/batch).

| Billing Model | Description | Cost Calculation | Use Cases |
|------------------------------|---------------------|-----------------|----------------------------------------------|
| Pay-As-You-Go                | - Charged based on the number of tokens processed<br/>- Suitable for variable or unpredictable usage patterns| - Cost per unit of tokens, different rates for different model series<br/>- Includes both input and output tokens| - Applications with variable or unpredictable usage patterns<br/>- Flexibility in usage|
| Provisioned Throughput Units | Provisioned model processing capacity; sizing depends on model and workload. | Capacity-based pricing; check reservation and deployment options. | Predictable workloads where measured capacity is useful. |
| Batch API | Asynchronous batch processing for supported models and deployments. | Usage-based; check current batch rates and terms. | Non-real-time, high-volume tasks. |

> PTU Capacity Planning:

  $$
  \text{Total Tokens per Minute} = \text{Peak Calls per Minute} \times \Bigl( \text{Tokens in Prompt} + \text{Tokens in Response} \Bigr)
  $$

## Pay-As-You-Go Price Calculation

> For a text model billed by tokens, estimate input and output charges separately; their rates often differ. Include cached-input rates and any other applicable meters when relevant.

!!! note

    - Adjust the token counts and cost rate according to the specific model series or deployment region, as pricing may vary. <br/>
    - For the most up-to-date cost details and additional pricing factors, please review the [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/) and [Azure OpenAI Service pricing](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/openai-service/?msockid=38ec3806873362243e122ce086486339#pricing) page.

> **Calculation Formula:**

$$
\text{Cost per Call} = \frac{\text{Input Tokens}}{1000} \times \text{Input Rate} + \frac{\text{Output Tokens}}{1000} \times \text{Output Rate}
$$

For instance, for 50 input tokens and 100 output tokens, with rates **X** and **Y** per 1,000 tokens:

$$
\text{Cost per Call} = \frac{50}{1000} \times X + \frac{100}{1000} \times Y
$$

For multiple calls, simply multiply the cost per call by the total number of API calls:

$$
\text{Total Cost} = N \times \text{Cost per Call}
$$

> Find below some examples:

<details markdown="1">
<summary><strong>Definitions</strong></summary>

- **Use Case**: The scenario being measured (e.g., Small Chatbot Interaction, Enterprise QA Assistant, Bulk Content Generation).
- **Model**: The optional model choice (e.g., GPT‑3.5‑turbo, GPT‑4 with 8K/32K context) based on your needs.
- **Daily Count**: Number of interactions or API calls `per day.`
- **Avg Input Tokens**: Average tokens in the prompt `per interaction.`
- **Avg Output Tokens**: Average tokens in the completion `per interaction.`
- **Daily Input Tokens**: Daily Count × Avg Input Tokens.
- **Daily Output Tokens**: Daily Count × Avg Output Tokens.
- **Daily Total Tokens**: Sum of daily input and output tokens.
- **Monthly Input Tokens**: Daily Input Tokens × 30.
- **Monthly Output Tokens**: Daily Output Tokens × 30.
- **Monthly Total Tokens**: Sum of monthly input and output tokens.

</details>

| **Use Case**                | **Model (Optional)** | **Daily Count** | **Avg Input Tokens** | **Avg Output Tokens** | **Daily Input Tokens** | **Daily Output Tokens** | **Daily Total Tokens** | **Monthly Input Tokens** | **Monthly Output Tokens** | **Monthly Total Tokens** |
|-----------------------------|---------------------------------------------------------------------------|-----------------|----------------------|-----------------------|------------------------|-------------------------|------------------------|--------------------------|---------------------------|--------------------------|
| **Small Chatbot Interaction**   | (e.g., GPT‑3.5‑turbo or GPT‑4)                                           | 200             | 50                   | 150                   | 200 × 50 = 10,000      | 200 × 150 = 30,000      | 10,000 + 30,000 = 40,000| 10,000 × 30 = 300,000    | 30,000 × 30 = 900,000     | ~1,200,000               |
| **Enterprise QA Assistant**     | (e.g., GPT‑4 with 8K or 32K context depending on precision needs)        | 500             | 100                  | 300                   | 500 × 100 = 50,000     | 500 × 300 = 150,000     | 50,000 + 150,000 = 200,000 | 50,000 × 30 = 1,500,000  | 150,000 × 30 = 4,500,000   | ~6,000,000                |
| **Bulk Content Generation**     | (e.g., GPT‑3.5‑turbo or another efficient variant)                        | 2,000           | 100                  | 150                   | 2,000 × 100 = 200,000  | 2,000 × 150 = 300,000   | 200,000 + 300,000 = 500,000 | 200,000 × 30 = 6,000,000 | 300,000 × 30 = 9,000,000  | ~15,000,000              |

<https://github.com/user-attachments/assets/9ede2347-faaf-42c7-8e4c-64ad7c461938>

## PTUs and TPM relationship

> Provisioned Throughput Units (PTUs) <br/>
> Tokens Per Minute (TPM)

PTUs do not have a universal calls-per-minute or tokens-per-minute conversion.
Capacity depends on the model, deployment, input and output lengths, and other
workload characteristics. Use the capacity calculator and load tests for sizing.
As a workload-volume estimate only:

$$
\text{TPM} = \text{Calls per Minute} \times (\text{Tokens in Prompt} + \text{Tokens in Response})
$$

For example, 500 calls per minute with 50 input and 100 output tokens each
represent 75,000 tokens per minute; this does not determine the required PTUs.

## Provisioned (PTU) Capacity Calculator

> Improve accuracy of your estimate by adding multiple workloads to your PTU calculation. Each workload will be calculated and displayed as well as the aggregate total if both are running at the same time to your deployment.

<img width="750" alt="image" src="https://github.com/user-attachments/assets/d7599273-b4e3-478a-b2b0-b72f8647bb0e" />

<img width="750" alt="image" src="https://github.com/user-attachments/assets/540a1fd2-cae1-445c-8ca8-a0123cc63d7e" />

<https://github.com/user-attachments/assets/27beba15-57d6-4a2b-943e-496829644dbe>

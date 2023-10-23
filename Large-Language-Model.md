## Model Description
Model Type: PEGASUS (Pre-training with Extracted Gap-sentences for Abstractive Summarization)   
> Abstractive Summarization: Model attempts to grab abstractive details, not specific relevant details (Extractive Summarization)  
>
Model Name: google/pegasus-billsum

HuggingFace Repository: [model](https://huggingface.co/google/pegasus-billsum)  
  
HuggingFace Documentation: [docs](https://huggingface.co/docs/transformers/main/model_doc/pegasus)

## Model Parameters
Model parameters are passed into our HuggingFace API query to influence the model's generation.
### Small Summary: 
`min_length: 20, max_lentgh: 50
`
> For this particular model, this roughly enforces a **30-word limit**.
>
### Medium Summary:  
`min_length: 75, max_length: 150
`
> For this particular model, the generation will be between **50 and 100 words**.
>
### Large Summary: 
`min_length: 75, max_length: 150
`
> For this particular model, the generation will be between **125 and 200 words**.
>
`top_k: 4, penalty_alpha: 0.6
`
> **top-k parameter**: limits the number of potential words to consider during generation (reduces spurious content over longer sequences)  
**penalty_alpha**: discourages the model from deviating too far from the source material by manipulating the underlying distribution
>

## Call the Model
Note: You will need a HuggingFace API key to use the free Inference API. To avoid creating a key, use the transformers library instead.  
* [HuggingFace Inference API docs](https://huggingface.co/docs/api-inference/index)  
* [HuggingFace Transformers docs](https://huggingface.co/docs/transformers/index)

### ... Using HuggingFace Inference API in Python
```
import requests

input = "TEXT TO BE SUMMARIZED HERE"

API_URL = "https://api-inference.huggingface.co/models/google/pegasus-billsum"
headers = {"Authorization": "YOUR API KEY HERE"}

def query(payload):
	response = requests.post(API_URL, headers=headers, json=payload)
	return response.json()
	
output = query({
	"inputs": input,
})
```
### ... Using HuggingFace Inference API in JavaScript
```
const input = "TEXT TO BE SUMMARIZED HERE";
async function query(data) {
	const response = await fetch(
		"https://api-inference.huggingface.co/models/google/pegasus-billsum",
		{
			headers: { Authorization: "YOUR API KEY HERE" },
			method: "POST",
			body: JSON.stringify(data),
		}
	);
	const result = await response.json();
	return result;
}

query({"inputs": input}).then((response) => {
	console.log(JSON.stringify(response));
});
```
### ... Using HuggingFace's Transformers Library in Python  
```
$$ pip install transformers # don't run in python
```
## Try it Yourself!

## Finetune the Model
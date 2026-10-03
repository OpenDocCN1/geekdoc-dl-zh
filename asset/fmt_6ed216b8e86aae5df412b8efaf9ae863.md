
```py
from datasets import load_dataset
from tqdm.auto import tqdm

# Set the configuration
config = PPOConfig(
    model_name="google/flan-t5-small",
    batch_size=4,
    learning_rate=2e-5,
    remove_unused_columns=False,
    log_with="wandb",
    gradient_accumulation_steps=8,
)

# Set random seed for reproducibility
np.random.seed(42)

# Load the model and tokenizer
flan_t5_model = AutoModelForSeq2SeqLMWithValueHead.from_pretrained(config.model_name)
flan_t5_model_ref = create_reference_model(flan_t5_model)
flan_t5_tokenizer = AutoTokenizer.from_pretrained(config.model_name)

# Load the dataset
dataset = load_dataset("argilla/news-summary")

# Preprocess the dataset
dataset = dataset.map(
    lambda x: {"input_ids": flan_t5_tokenizer.encode('summarize: ' + x["text"], return_tensors="pt")},
    batched=False,
)

# Define a collator function
def collator(data):
    return dict((key, [d[key] for d in data]) for key in data[0])

# Start the training loop
for epoch in tqdm(range(2)):
    for batch in tqdm(ppo_trainer.dataloader):
        game_data = dict()
        # Prepend the “summarize: “ instruction that T5 works well with
        game_data["query"] = ['summarize: ' + b for b in batch["text"]]

        # Get response from gpt2
        input_tensors = [_.squeeze() for _ in batch["input_ids"]]
        response_tensors = []
        for query in input_tensors:
            response = ppo_trainer.generate(query.squeeze(), **generation_kwargs)
            response_tensors.append(response.squeeze())

        # Store the generated response
        game_data["response"] = [flan_t5_tokenizer.decode(r.squeeze(), skip_special_tokens=False) for r in response_tensors]

        # Calculate rewards from the cleaned response (no special tokens)
        game_data["clean_response"] = [flan_t5_tokenizer.decode(r.squeeze(), skip_special_tokens=True) for r in response_tensors]
        game_data['cola_scores'] = get_cola_scores(game_data["clean_response"])
        game_data['neutral_scores'] = get_sentiment_scores(game_data["clean_response"])
        rewards = game_data['neutral_scores']
        transposed_lists = zip(game_data['cola_scores'], game_data['neutral_scores'])
        # Calculate the averages for each index
        rewards = [1 * values[0] +  0.5 * values[1] for values in transposed_lists]
        rewards = [torch.tensor([_]) for _ in rewards]

        # Run PPO training
        stats = ppo_trainer.step(input_tensors, response_tensors, rewards)

        # Log the statistics (I use Weights & Biases)
        stats['env/reward'] = np.mean([r.cpu().numpy() for r in rewards])
        ppo_trainer.log_stats(stats, game_data, rewards)

# After the training loop, save the trained model and tokenizer
flan_t5_model.save_pretrained("t5-align")
flan_t5_tokenizer.save_pretrained("t5-align")
```

让我们看看经过 2 个训练轮次后它的表现如何！

#### 结果总结

图 7.13 展示了在 2 个训练轮次中如何分配奖励。我们可以看到，随着系统的进展，我们给予的奖励越来越多，这通常是一个好兆头。我应该指出，奖励一开始就相当高，所以 FLAN-T5 已经能够给出相对中性和易读的响应，因此我不期望总结中会有剧烈的变化。

![图片](img/07fig13.jpg)

**图 7.13** *随着训练的进行，我们的系统给予的奖励越来越多（图表已平滑处理以显示整体趋势）。*

但这些调整后的生成内容看起来是什么样子？图 7.14 展示了在强化学习微调前后生成的摘要样本。

![图片](img/07fig14.jpg)

**图 7.14** *我们的微调模型在大多数摘要中几乎没有差异，但倾向于使用更多听起来中性和语法正确且易于阅读的词语。*

这是我们的第一个非监督数据微调 LLM 的例子。我们从未给 FLAN-T5 提供（文章，摘要）的示例对来学习**如何**总结文章，这很重要。FLAN-T5 已经看到了关于摘要的监督数据集，因此它应该已经知道如何做这件事。我们想要的只是让响应更符合我们定义的奖励指标。我们下一章将看到一个更深入的例子，其中我们将使用监督数据训练 LLM，训练我们自己的奖励系统，并使用（在我看来）更有趣的结果进行相同的 TRL 循环。

### 结论

像 FLAN-T5、ChatGPT、GPT-4、Cohere 的 Command 系列、GPT-2、BERT 这样的基础模型是解决各种任务的绝佳起点。使用监督标记数据对它们进行微调以优化分类、嵌入可以让我们更进一步，但有些任务需要我们在微调过程、数据以及模型架构上发挥创意。本章只是触及了可能性的表面。接下来的两章将更深入地探讨如何修改模型、更创造性地使用数据，甚至开始回答如何通过高效部署 LLM 将我们的出色工作与世界分享的问题，所以我会在那里等你！

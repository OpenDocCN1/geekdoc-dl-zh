
`summarized_sentences = sorted(sentence_scores, key=sentence_scores.get, reverse=True)[:num_sentences]`

```python
# Combine the selected sentences into a summary
summary = ' '.join(summarized_sentences)
return summary
```

```python
# Test the summarizer
text = """
Natural language processing (NLP) is a subfield of linguistics, computer science, and artificial intelligence concerned with the interactions between computers and human language. In particular, it is about how to program computers to process and analyze large amounts of natural language data. The result is a computer capable of "understanding" the contents of documents, including the contextual nuances of the language within them. The technology can then accurately extract information and insights contained in the documents as well as categorize and organize the documents themselves.
"""
summary = summarize_text(text)
print(f"Summary: {summary}")
```

在此脚本中，我们通过将文本分词为句子和单词、计算词频，并基于这些频率对句子进行评分，来实现抽取式摘要方法。选择得分最高的句子来形成摘要。

## 2. 生成式摘要

生成式摘要通过解释文本的主要思想并以新的方式表达它们来生成摘要。这种方法更复杂，需要先进的自然语言生成技术。

**示例：使用 Hugging Face Transformers 进行生成式摘要**

我们将使用 Hugging Face Transformers 库来实现基于预训练 Transformer 模型的生成式摘要模型。

**summarizer.py**（续）：

```python
from transformers import pipeline

# Initialize the summarization pipeline
summarizer = pipeline("summarization")

def abstractive_summarize_text(text, max_length=130, min_length=30):
    summary = summarizer(text, max_length=max_length, min_length=min_length, do_sample=False)
    return summary[0]['summary_text']

# Test the abstractive summarizer
text = """
Natural language processing (NLP) is a subfield of linguistics, computer science, and artificial intelligence concerned with the interactions between computers and human language. In particular, it is about how to program computers to process and analyze large amounts of natural language data. The result is a computer capable of "understanding" the contents of documents, including the contextual nuances of the language within them. The technology can then accurately extract information and insights contained in the documents as well as categorize and organize the documents themselves.
"""
abstract_summary = abstractive_summarize_text(text)
print(f"Abstractive Summary: {abstract_summary}")
```

在此脚本中，我们使用来自 Hugging Face 的预训练 Transformer 模型初始化摘要管道，并实现了一个生成式摘要函数，该函数根据文本的主要思想生成摘要。

## 12.3.2 主题建模

主题建模是一种用于识别文档集合中主要主题的技术。最流行的主题建模算法之一是潜在狄利克雷分配（LDA）。

**示例：使用 Gensim 进行主题建模**

我们将使用 Gensim 库来实现 LDA 进行主题建模。

**nlp_engine.py**（续）：

```python
import gensim
from gensim import corpora

# Load preprocessed articles
with open('data/preprocessed_articles.json', 'r') as file:
    preprocessed_articles = json.load(file)

# Extract content from articles
contents = [article["content"] for article in preprocessed_articles]

# Tokenize the content
tokenized_contents = [nltk.word_tokenize(content) for content in contents]

# Create a dictionary representation of the documents
dictionary = corpora.Dictionary(tokenized_contents)

# Filter out rare and common tokens
dictionary.filter_extremes(no_below=5, no_above=0.5)

# Create a bag-of-words representation of the documents
corpus = [dictionary.doc2bow(text) for text in tokenized_contents]

# Train the LDA model
lda_model = gensim.models.ldamodel.LdaModel(corpus, num_topics=5, id2word=dictionary, passes=15)

# Print the topics
topics = lda_model.print_topics(num_words=4)
for topic in topics:
    print(topic)

# Save the LDA model and dictionary
lda_model.save('models/lda_model')
dictionary.save('models/dictionary.gensim')
```

在此脚本中，我们使用 Gensim 库来实现 LDA 进行主题建模。我们预处理文章，创建文档的词典和词袋表示，并训练 LDA 模型以识别主要主题。主题被打印出来，LDA 模型和词典被保存以供将来使用。

在本节中，我们实现了文本摘要和主题建模技术来处理收集到的新闻文章。我们讨论了两种文本摘要方法：使用 NLTK 进行句子评分的抽取式摘要，以及使用来自 Hugging Face 的预训练 Transformer 模型的生成式摘要。我们还使用 Gensim 库实现了基于潜在狄利克雷分配（LDA）算法的主题建模。

这些技术增强了聊天机器人为用户提供相关且经过摘要的新闻的能力，并将新闻归类到不同主题中。

## 12.4 构建用户界面

在本节中，我们将专注于为新闻聚合聊天机器人构建用户界面（UI）。UI 至关重要，因为它允许用户与聊天机器人交互并访问新闻文章。我们将使用 Flask（一个轻量级的 Python Web 框架）创建一个基于 Web 的界面。该界面将使用户能够请求新闻更新、查看摘要并浏览分类的新闻文章。

### 12.4.1 设置 Flask

首先，如果尚未安装 Flask，我们需要安装它：

```bash
pip install Flask
```

接下来，让我们设置 Flask 应用程序的基本结构。

**app.py**：

```python
from flask import Flask, request, jsonify, render_template
from nlp_engine import preprocess_text, categorize_article
from summarizer import summarize_text, abstractive_summarize_text
from news_fetcher import fetch_news

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('index.html')

@app.route('/get_news', methods=['POST'])
def get_news():
    category = request.form.get('category')
    articles = fetch_news(category)
    return jsonify(articles)

@app.route('/summarize', methods=['POST'])
def summarize():
    article = request.form.get('article')
    summary_type = request.form.get('summary_type')

    if summary_type == 'extractive':
        summary = summarize_text(article)
    else:
        summary = abstractive_summarize_text(article)

    return jsonify({'summary': summary})

if __name__ == '__main__':
    app.run(debug=True)
```

在这个脚本中，我们为 Flask 应用定义了基本路由：

- 首页路由用于渲染主页。
- 获取新闻路由根据所选类别获取新闻文章。
- 摘要路由使用抽取式或生成式摘要对给定文章进行总结。

### 12.4.2 创建 HTML 模板

接下来，我们将创建 HTML 模板来渲染网页。我们将使用 Bootstrap 进行样式设计，以创建一个响应式且视觉吸引力强的界面。

**templates/index.html**：

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>News Aggregator Chatbot</title>
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css">
</head>
<body>
    <div class="container">
        <h1 class="mt-5">News Aggregator Chatbot</h1>
        <form id="news-form" class="mt-4">
            <div class="form-group">
                <label for="category">Select News Category</label>
                <select class="form-control" id="category" name="category">
                    <option value="general">General</option>
                    <option value="business">Business</option>
                    <option value="technology">Technology</option>
                    <option value="sports">Sports</option>
                    <option value="entertainment">Entertainment</option>
                </select>
            </div>
            <button type="submit" class="btn btn-primary">Get News</button>
        </form>
        <div id="news-articles" class="mt-4"></div>
    </div>
    <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
    <script>
        $(document).ready(function() {
            $('#news-form').on('submit', function(event) {
                event.preventDefault();
                const category = $('#category').val();
                $.post('/get_news', { category: category }, function(data) {
                    let articlesHtml = '<div class="list-group">';
                    data.forEach(article => {
                        articlesHtml += `
                            <a href="${article.url}" target="_blank" class="list-group-item list-group-item-action">
                                <h5 class="mb-1">${article.title}</h5>
                                <p class="mb-1">${article.description}</p>
                                <small>${article.source} - ${article.publishedAt}</small>
                            </a>
                        `;
                    });
                    articlesHtml += '</div>';
                    $('#news-articles').html(articlesHtml);
                });
            });
        });
    </script>
</body>
</html>
```

在这个 HTML 模板中，我们创建了一个简单的表单用于选择新闻类别，以及一个 `div` 用于显示获取的新闻文章。我们使用 jQuery 处理表单提交，并动态更新页面以显示获取的新闻文章。

### 12.4.3 集成摘要和分类功能

为了使用户能够查看摘要并对文章进行分类，我们需要在前端和后端添加额外的功能。

**app.py**（续）：

```python
@app.route('/categorize', methods=['POST'])
def categorize():
    article = request.form.get('article')
    category = categorize_article(article)
    return jsonify({'category': category})
```

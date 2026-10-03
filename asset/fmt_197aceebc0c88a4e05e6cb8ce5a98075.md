
# 产品推荐系统

## 核心函数

### 检索最相似产品

```python
def retrieve_most_similar_products(given_img, df):
    st.write("-" * 50)
    st.success("original product:")
    original = load_img(given_img, target_size=(imgs_model_width, imgs_model_height))
    plt.imshow(original)
    st.pyplot()

    st.write("-" * 50)
    st.error("most similar products:")
    given_img = "/" + given_img
    closest_imgs = df[given_img].sort_values(ascending=False)[1:nb_closest_images + 1].index
    closest_imgs_scores = df[given_img].sort_values(ascending=False)[1:nb_closest_images + 1]

    for i in range(0, len(closest_imgs)):
        original = load_img(closest_imgs[i][1:], target_size=(imgs_model_width, imgs_model_height))
        plt.imshow(original)
        st.write("Simillarity", closest_imgs_scores[i])
        st.pyplot()
        plt.show()
```

> **用于加载图像**

```python
@st.cache()
def names():
    list_data = os.listdir('content/data/style')
    return list_data
```

## 主要功能

```python
def main():
    st.sidebar.title("Himanshu Tripathi")
    st.sidebar.subheader('A recommender system, or a recommendation system, is a subclass of information filtering system that seeks to predict the "rating" or "preference" a user would give to an item. They are primarily used in commercial applications.')

    activites = ['Product', 'About']
    choice = st.sidebar.selectbox("Select Actvity", activites)

    if choice == 'Product':
        st.title("Product Recommendation System")
        name = names()
        n = st.selectbox("Select Image", name)
        if n is not None:
            path = "content/data/style/" + n
            df = load_data()
            retrieve_most_similar_products(path, df)
        else:
            st.error("Write the path name")

    elif choice == 'About':
        st.title("About Me")
        st.success("Machine Learning and Data Science enthusiast, Android Developer, programmer and always willing to learn and work across new technologies and domains.")
        st.error("If you like the project Please Like Share and Subscribe")
        st.title("Please Like Share and Subscribe....")

if __name__ == '__main__':
    main()
```

在我的 YouTube 上查看更多有趣的机器学习、深度学习、数据科学项目👉: [YouTube](https://www.youtube.com/c/himanshutripathi) (👍)

暂时就这样了👏👏。下一篇文章再见。

如果你觉得这篇文章有趣，有帮助，如果你从这篇文章中学到了什么，请鼓掌👏👏并留下反馈。

感谢阅读！

## 参考文献

- [https://www.kaggle.com/olgabelitskaya/style-color-images/notebooks](https://www.kaggle.com/olgabelitskaya/style-color-images/notebooks)
- [https://www.analyticssteps.com/blogs/what-are-recommendation-systems-machine-learning](https://www.analyticssteps.com/blogs/what-are-recommendation-systems-machine-learning)

还有，让我们在 [Linkedin](https://www.linkedin.com/in/iamhimanshu0)、[Twitter](https://twitter.com/iam_himanshu0)、[Instagram](https://instagram.com/iamhimanshu0)、[Github](https://github.com/iamhimanshu0)，以及 [脸书](https://www.facebook.com/iamhimanshu0) 上联系。

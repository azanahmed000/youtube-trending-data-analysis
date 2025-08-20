📊 YouTube Trending Dataset Project Plan
# Data set
  ----- https://storage.googleapis.com/kaggle-data-sets/4549/466349/bundle/archive.zip?X-Goog-Algorithm=GOOG4-RSA-SHA256&X-Goog-Credential=gcp-kaggle-com%40kaggle-161607.iam.gserviceaccount.com%2F20250818%2Fauto%2Fstorage%2Fgoog4_request&X-Goog-Date=20250818T191639Z&X-Goog-Expires=259200&X-Goog-SignedHeaders=host&X-Goog-Signature=9ac5cba1349a8b358db4ff22521ad1fae3acba763c0fd8569fc93443d2304b734f30954604aeb0f9035e9349d878be4df85098513bebc0f3c65cf5e69f03332810258c4253665c45c5a5c0267805fff7d17119a0c82c3543c3c1b885767e285c49c8e86fff1571a43ca2803b63f42fb5687f18715438de232f0252e355bb82503d690e7f26ce5004d26f71128f5925c98f7a79fad03446b87202e223c0ed5218ee2ee6c206a96be767bc5779a18ac454749fdd041a66a74db2e142ca1a1f3d820f7ddbc96d6154353f54c6a1d51907c17c1650d9d74782d4ab1aede471189ec75a8d7e734fcac55c4737f22437444dab4fda14cfd5b1c4db270656c7aff041f3    
  -----follow this link for data set
Step 1: Data Understanding

    Columns you’ll typically find:

        video_id, title, channel_title

        category_id, publish_time

        tags, views, likes, dislikes, comment_count

        description, trending_date
👉 First task:
        Check dataset size (.shape).

        Look at column names (.columns).

        Check missing values & data types (.info(), .isnull().sum()).
Step 2: Data Cleaning
    Convert publish_time and trending_date into datetime format.

    Drop duplicate rows (same video appearing multiple times).
    Handle missing values in description and tags.
Step 3: Exploratory Analysis (EDA)
     Here are tasks to polish your Pandas & Seaborn skills:

🔹 Video Performance

     Find top 10 most viewed videos.

    Which video has the highest like-to-view ratio?

    Which video has the highest dislike-to-like ratio?

🔹 Category Analysis

    Count number of videos per category (barplot).

    Average views, likes, dislikes by category.

    Which category trends the most in a given country?

🔹 Channels Analysis

    Which channels upload the most trending videos?

    Which channels get the most average views per video?

🔹 Time Analysis

    What days of the week videos trend the most?

    Do videos published at certain hours (morning, afternoon, night) get more views?


Step 4: Visualizations (Seaborn/Matplotlib)
        Barplot → top 10 video categories by average views.

        Heatmap → correlation between views, likes, dislikes, comments.

        Boxplot → views distribution across categories.

        Lineplot → views trend over time.

        Wordcloud → common words in video titles/tags.
Step 5: Insights & Storytelling
        When done, write conclusions like a data scientist:

        “Music dominates trending videos, but News has the highest engagement rate.”

        “Videos published in the evening tend to gain more views.”

        “Comedy channels upload frequently, but Music channels get more average views.”
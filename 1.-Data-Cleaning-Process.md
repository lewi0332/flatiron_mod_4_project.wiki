---

Fohr was able to send us a .csv file from their [Elasticsearch Database](https://www.elastic.co/blog/found-elasticsearch-as-nosql).  However, this file was not nearly ready to be used in Python.  Initially, each column was inside a dictionary-like item inside the first cell. However, instead of Key:Value pairs, the dict contained a single string with each value labeled and proceeded with a "=>" character and then separated by commas. This gave us some structure to work with in divided each value. 

A look at the DataFrame from the initial csv import:
![Original DataFrame](https://github.com/lewi0332/flatiron_mod_4_project/blob/master/Images/Screen%20Shot%202019-04-17%20at%209.58.21%20AM.png)

In an interesting solution we chose to replace each instance of the key with a very odd character and leave the string as is.  This allowed for us to then apply a split on each instance of the odd character. 

```
#create a list with each key hidden in the string.
split_categories = [':id=>', ':categories=>', ':description=>', ':birthday=>', ':gender=>', ':post_followers=>', 
                 ':post_time=>', ':post_interactions=>', ':post_likes=>',':post_comments=>',':post_caption=>',
                 ':post_caption=>',':post_hashtags=>',':post_mentions=>']

#run a for loop to replace the key with each our odd character.
for i in split_categories:
    df2 = pd.DataFrame(df2['id'].str.replace(i, 'œ∑')) #<- this is our odd character!

#split each string on the odd character
df3 = df2['id'].str.split('œ∑', expand=True)

#Relabel the columns 
df3.columns = columns
```
---
## Numerical Columns

### Topic Categories

Each user has explictly chosen topics for which they believe their content focuses on.  These topics were labeled numerically and after our split were left in a list like object (albeit with some errant commas and other datajunk to be cleverly removed). 

Once the values were again in a list, we could use the Pandas library to create a column for each category and apply a true or false to each column if the user is positive for this category.

```
df['categories']= df['categories'].str.strip('], ').str.strip('[]').str.strip('] ').str.replace(' ', '').str.split(',')

s = df['categories']

df_cat = pd.get_dummies(s.apply(pd.Series).stack()).sum(level=0)
```

### Convert Birthday

In this process we converted a string into a DateTime object in pandas.  From there we reduce this cell to just the year.  In understanding the problem we are trying to solve, comparing age as a single year will perform better than an exact date of birth. 

```
#remove the day names from each string
day_names = ['Mon, ', 'Tue, ', 'Wed, ', 'Thu, ', 'Fri, ', 'Sat, ', 'Sun, ', ', ', 'nil']
for i in day_names:
    df['birthday'] = pd.DataFrame(df['birthday'].str.replace(i, ''))

#Convert to DateTime
df['birthday'] = pd.to_datetime(df['birthday'], dayfirst=True)

#reduce to just the year
df['birthday'] = df['birthday'].dt.year
```

### Reduce to 100 rows per user

To be forward thinking with this tool we add in a line to limit each user to their last 100 posts. This project could potentially be used in the future and it will be best to compare each user to their most recent content. 

The DataFrame is already sorted by Post time. Thus we simply need to pull the last 100 rows from each user: 

```
df = df.groupby('id').head(100).reset_index(drop=True)
```

### Post Time

Another categorization feature we worked on is to convert our post time into a specific day and hour. Users may look similar in the way they post. Often choosing specific days or hours that they generally post. This could help us to determine geography without explicitly calling a city (which would be too correlated for our needs). 

```
df['post_day'] = df['post_time'].dt.dayofweek

df['post_hour'] = df['post_time'].dt.hour

df.drop('post_time', axis=1, inplace=True)
```

### Convert Remaining Columns to Integers

In the remaining columns, we will individually removed foreign characters, spaces, and 'nil' values and replace them with integers for our model. 

Here is an example for the Comments columns. 

```
df['post_comments'] = pd.DataFrame(df['post_comments'].str.replace(', ', ''))df['post_comments'] = pd.DataFrame(df['post_comments'].str.replace(',', ''))
df['post_comments'] = pd.DataFrame(df['post_comments'].str.replace('nil', ''))
df['post_comments'] = pd.DataFrame(df['post_comments'].str.replace('""', ''))
df.post_comments = pd.to_numeric(df.post_comments)
```

We repeat similar steps for id, interactions, likes, and followers. 

### Save Numerical Values to CSV

Next we will reduce our DataFrame to only the numerical based columns and save this data to a CSV to be used in our model. 

Lastly, we group all post data by the User and take the **mean** of each value. 

```
df.fillna(value=0, inplace=True)

df_values = df[['id', 'birthday', 'gender', 'post_followers',
       'post_likes', 'post_interactions', 'post_comments',
       'no_cat', 'cat_beauty', 'cat_photography', 'cat_illustration', 'cat_vlog', 'cat_food',
       'cat_artist', 'cat_musician/DJ', 'cat_tech', 'cat_parenting',
       'cat_entertainment', 'cat_fitness', 'cat_diy', 'cat_health_wellness',
       'cat_automotive', 'cat_home_decor', 'cat_art_design', 'cat_travel',
       'cat_fashion', 'cat_lifestyle', 'cat_menswear', 'cat_models', 'unknown',
       'cat_news', 'cat_personal_style', 'post_day', 'post_hour']]

df_values = df.groupby(df_values.id).mean().round()
```

---
## Text Columns

### Create a new DataFrame with only the Text Based Columns

We plan to use Natural Language processing to first assess similarity between users on their descriptions, captions, hashtags, and mentions first.  We will them merge this similarity with our other features to determine a final similarity. We take this second step to avoid the word counts dominating the recommendation. 

Therefore, we will create a new DataFrame with only our text based columns and do some cleaning and pre-processing on it before apply the natural language processing techniques. 

``` 
#Create a new DataFrame with the appropriate columns
df_text = df[['id', 'description', 'post_caption', 'post_hashtags', 'post_mentions']]

#Join all the text based values into a single cell for each post
df_text['all_text'] = df_text[['post_caption', 'post_hashtags', 'post_mentions' ]].apply(lambda x: ' '.join(x), axis=1)

#Group by user and join all texts from all posts into a single cell
df_text = df_text.groupby(['id', 'description'])['all_text'].apply(' '.join).reset_index()
df_text['all_text'] = df_text[['description', 'all_text']].apply(lambda x: ' '.join(x), axis=1)
df_text.drop('description', axis=1, inplace=True)

```

### Light Text Cleaning

Before starting the Natural Language Process we will remove some obvious characters from each list of words. 

```
#We replace this string value separately as we need to replace it with a space so as to not automatically concatenate the surrounding words. 
df_text.all_text = pd.DataFrame(df_text['all_text'].str.replace('\n-\n', ' '))

#create a list of characters to simply remove
bad_character_list = ['\\n•', '\\n', '\n', ',', '.', '?', '!', ')', '(', '#', '&', '\r', '"', '\r\n\r\n']

#run a for loop over the text and replace each character with nothing. 
for symbol in bad_character_list:
    df_text.all_text = pd.DataFrame(df_text['all_text'].str.replace(symbol, '', regex=False))
```
### Save to CSV

Write this text only DataFrame into a CSV to be loaded in the next step. 

```
df_text.to_csv('text_per_user.csv')
```

## Next

From here we will write scripts to further process the data and run a Cosine Similarity with each file in succession. 



 





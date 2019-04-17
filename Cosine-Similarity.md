lorem ipsum


```
scaler = StandardScaler()
scaled_df = scaler.fit_transform(df)
```


```
df2.post_followers = df2.post_followers.multiply(5)
df2.birthday = df2.birthday.multiply(3)
df2.post_likes = df2.post_likes.multiply(2)
df2.post_day = df2.post_day.multiply(.5)
df2.post_hour = df2.post_hour.multiply(.5)
```

```
n = 603
df3['temp_cos_results'] = (cosine_similarity(df2[n-1:n], df2)[0])
```

```
df3.nlargest(n=20, columns='temp_cos_results', keep='all').index
```

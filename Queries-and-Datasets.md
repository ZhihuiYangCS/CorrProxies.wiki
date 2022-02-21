# Datasets
## 1. A snippet of the Twitter dataset. 

Each tweet is stored in JSON format. To friendly visualize JSON format, we suggest some online JSON Viewer, such as [JsonViewer](http://jsonviewer.stack.hu/).

_Note: Due to [Twitter, Inc.'s restriction](https://developer.twitter.com/en/developer-terms/more-on-restricted-use-cases), we are not supposed to share the exact Tweet content. Here we are showing the example Tweet object that is shown on the [Twitter Developer Documentation](https://developer.twitter.com/en/docs/twitter-api/v1/data-dictionary/object-model/example-payloads)._

> <pre><code>{"created_at":"Fri Sep 18 18:36:15 +0000 2020","id":1307025659294675000,"id_str":"1307025659294674945","full_text":"Here’s an article that highlights the updates in the new Tweet payload v2 https://t.co/oeF3ZHeKQQ","truncated":false,"display_text_range":[0,97],"entities":{"hashtags":[],"symbols":[],"user_mentions":[],"urls":[{"url":"https://t.co/oeF3ZHeKQQ","expanded_url":"https://dev.to/twitterdev/understanding-the-new-tweet-payload-in-the-twitter-api-v2-1fg5","display_url":"dev.to/twitterdev/und…","indices":[74,97]}]},"source":"<a href=\"https://mobile.twitter.com\" rel=\"nofollow\">Twitter Web App</a>","in_reply_to_status_id":1304102743196356600,"in_reply_to_status_id_str":"1304102743196356610","in_reply_to_user_id":2244994945,"in_reply_to_user_id_str":"2244994945","in_reply_to_screen_name":"TwitterDev","user":{"id":2244994945,"id_str":"2244994945","name":"Twitter Dev","screen_name":"TwitterDev","location":"127.0.0.1","description":"The voice of the #TwitterDev team and your official source for updates, news, and events, related to the #TwitterAPI.","url":"https://t.co/3ZX3TNiZCY","entities":{"url":{"urls":[{"url":"https://t.co/3ZX3TNiZCY","expanded_url":"https://developer.twitter.com/en/community","display_url":"developer.twitter.com/en/community","indices":[0,23]}]},"description":{"urls":[]}},"protected":false,"followers_count":513958,"friends_count":2039,"listed_count":1672,"created_at":"Sat Dec 14 04:35:55 +0000 2013","favourites_count":2145,"utc_offset":null,"time_zone":null,"geo_enabled":true,"verified":true,"statuses_count":3635,"lang":null,"contributors_enabled":false,"is_translator":false,"is_translation_enabled":false,"profile_background_color":"FFFFFF","profile_background_image_url":"http://abs.twimg.com/images/themes/theme1/bg.png","profile_background_image_url_https":"https://abs.twimg.com/images/themes/theme1/bg.png","profile_background_tile":false,"profile_image_url":"http://pbs.twimg.com/profile_images/1283786620521652229/lEODkLTh_normal.jpg","profile_image_url_https":"https://pbs.twimg.com/profile_images/1283786620521652229/lEODkLTh_normal.jpg","profile_banner_url":"https://pbs.twimg.com/profile_banners/2244994945/1594913664","profile_link_color":"0084B4","profile_sidebar_border_color":"FFFFFF","profile_sidebar_fill_color":"DDEEF6","profile_text_color":"333333","profile_use_background_image":false,"has_extended_profile":true,"default_profile":false,"default_profile_image":false,"following":null,"follow_request_sent":null,"notifications":null,"translator_type":"regular"},"geo":null,"coordinates":null,"place":null,"contributors":null,"is_quote_status":false,"retweet_count":11,"favorite_count":70,"favorited":false,"retweeted":false,"possibly_sensitive":false,"possibly_sensitive_appealable":false,"lang":"en"}</code></pre>

## 2. A snippet of the COCO dataset. 
> <pre><code>{"id": 10000, "text": "train2014/COCO_train2014_000000105363.jpg"}</code></pre>
> <pre><code>{"id": 10001, "text": "val2014/COCO_val2014_000000402233.jpg"}</code></pre>
> <pre><code>{"id": 10002, "text": "val2014/COCO_val2014_000000559252.jpg"}</code></pre>
![COCO_train2014_000000105363](https://user-images.githubusercontent.com/41463232/146872216-ae15080c-61f5-4cc2-a4df-dff7bd9c5e1b.jpg)|![COCO_val2014_000000402233](https://user-images.githubusercontent.com/41463232/146872226-2335574c-d872-4759-bbfc-5a3729e478b5.jpg)|![COCO_val2014_000000559252](https://user-images.githubusercontent.com/41463232/146872228-cce1102f-669f-4d82-a105-fc0885c8fab4.jpg)
:-------------------------:|:-------------------------:|:-------------------------:

<!--![10000](https://drive.google.com/drive/folders/1dCEg7IobWWfEyERYFOaX3XnApu4MMpBj)|![10001](https://drive.google.com/drive/folders/1dCEg7IobWWfEyERYFOaX3XnApu4MMpBj)|![10002](https://drive.google.com/drive/folders/1dCEg7IobWWfEyERYFOaX3XnApu4MMpBj)
:-------------------------:|:-------------------------:|:-------------------------:-->

## 3. A snippet of the UCF101 dataset. 
> <pre><code>{"id": 5000, "text": "Haircut/v_Haircut_g20_c02.avi"}</code></pre>
> <pre><code>{"id": 5001, "text": "ApplyLipstick/v_ApplyLipstick_g19_c02.avi"}</code></pre>
> <pre><code>{"id": 5002, "text": "HandstandWalking/v_HandstandWalking_g02_c01.avi"}</code></pre>

# Queries
## 1. Queries on the Twitter dataset.
### 1.1 Ten `strongly correlated` queries on the Twitter dataset. 
> To study the behavior of CORE with different numbers of predicates, we randomly select five queries with two strong correlated predicates and five queries with three strong correlated predicates.

Id|Queries|Correlation
:-------------------------:|:-------------------------|:-------------------------:
q<sub>1</sub>| SentimentStanfordNLP ('negative', 'neutral')&rarr; POSTaggerSpacyLG ('VBD', 'WRB', 'IN')|0.55
q<sub>2</sub>| SentimentStanfordNLP ('negative', 'neutral')&rarr; POSTaggerSpacyLG ('PRP')|0.41
q<sub>3</sub>| SentimentStanfordNLP ('neutral', 'positive')&rarr; POSTaggerSpacyLG ('NNPS', 'VB', 'VBZ', 'WRB')|0.55
q<sub>4</sub>| SentimentStanfordNLP ('neutral', 'positive')&rarr; POSTaggerSpacySM ('VBD', 'WRB', 'PRP')|0.42
q<sub>5</sub>| SentimentStanfordNLP ('neutral', 'positive')&rarr; POSTaggerSpacySM ('PRP')|0.41
q<sub>6</sub>| SentimentStanfordNLP ('neutral', 'positive')&rarr; POSTaggerStanfordNLP ('NNPS', 'VBP', 'WRB', '.')&rarr; POSTaggerSpacyLG ('NNPS', 'VBD', 'VBN', 'WRB', 'DT')|1.00
q<sub>7</sub>| SentimentStanfordNLP ('positive')&rarr; POSTaggerStanfordNLP ('NNPS', 'VB', 'VBD', 'VBN')&rarr; POSTaggerSpacyLG ('NNPS', 'VB', 'VBZ', 'WRB')|0.80
q<sub>8</sub>| SentimentStanfordNLP ('neutral', 'positive')&rarr; POSTaggerStanfordNLP ('NNPS', 'VB', 'VBD', 'VBN')&rarr; POSTaggerSpacyLG ('NNPS', 'VBD', 'VBN', 'WRB', 'DT')|0.96
q<sub>9</sub>| SentimentStanfordNLP ('neutral', 'positive')&rarr; POSTaggerStanfordNLP ('NNPS', 'VB', 'VBD', 'VBN')&rarr; POSTaggerSpacyLG ('NNPS', 'VB', 'VBZ', 'WRB')|0.80
q<sub>10</sub>| SentimentStanfordNLP ('neutral')&rarr; POSTaggerStanfordNLP ('VBP', 'VBZ', 'WRB')&rarr; POSTaggerSpacyLG ('NNPS', 'VBD', 'VBN', 'WRB', 'DT')|0.93

### 1.2 Ten `_weakly correlated_` queries on the Twitter dataset. 

Id|Queries|Correlation
:-------------------------:|:-------------------------|:-------------------------:
q<sub>1</sub><sup>'</sup>| SentimentStanfordNLP ('negative')&rarr; EntityStanfordNLP ('HANDLE', 'NUMBER', 'STATE_OR_PROVINCE', 'ORGANIZATION', 'PERSON')|0.15
q<sub>2</sub><sup>'</sup>| EntityStanfordNLP ('HANDLE', 'NUMBER', 'STATE_OR_PROVINCE', 'ORGANIZATION', 'PERSON')&rarr; SentimentStanfordNLP ('negative')|0.15
q<sub>3</sub><sup>'</sup>| SentimentStanfordNLP ('negative')&rarr; EntityStanfordNLP ('HANDLE', 'PERSON', 'DATE', 'NUMBER')|0.15
q<sub>4</sub><sup>'</sup>| EntityStanfordNLP ('HANDLE', 'PERSON', 'DATE', 'NUMBER')&rarr; SentimentStanfordNLP ('negative')|0.15
q<sub>5</sub><sup>'</sup>| SentimentStanfordNLP ('negative')&rarr; EntityStanfordNLP ('HANDLE', 'NUMBER', 'STATE_OR_PROVINCE', 'ORGANIZATION')|0.16
q<sub>6</sub><sup>'</sup>| EntityStanfordNLP ('HANDLE', 'NUMBER', 'STATE_OR_PROVINCE', 'ORGANIZATION')&rarr; SentimentStanfordNLP ('negative')|0.16
q<sub>7</sub><sup>'</sup>| SentimentStanfordNLP ('neutral')&rarr; EntityStanfordNLP ('HANDLE', 'NUMBER', 'STATE_OR_PROVINCE', 'ORGANIZATION')|0.16
q<sub>8</sub><sup>'</sup>| EntityStanfordNLP ('HANDLE', 'NUMBER', 'STATE_OR_PROVINCE', 'ORGANIZATION')&rarr; SentimentStanfordNLP ('neutral')|0.16
q<sub>9</sub><sup>'</sup>| SentimentStanfordNLP ('positive')&rarr; EntityStanfordNLP ('HANDLE', 'NUMBER', 'STATE_OR_PROVINCE', 'ORGANIZATION')|0.16
q<sub>10</sub><sup>'</sup>| EntityStanfordNLP ('HANDLE', 'NUMBER', 'STATE_OR_PROVINCE', 'ORGANIZATION')&rarr; SentimentStanfordNLP ('positive')|0.16

## 2. Ten queries on the COCO dataset. 
### To study the behavior of CORE with different orders of predicates, we randomly select four pairs of queries. Each pair of queries contains two queries with different orders, such as q<sub>2</sub> and q<sub>3</sub>.
Id|Queries
:-------------------------:|:-------------------------
q<sub>1</sub>| ObjectDetection ('car', 'chair', 'dining table', 'bench', 'bed', 'bird', 'vase')&rarr; ObjectDetection ('person')
q<sub>2</sub>| ObjectDetection ('person')&rarr; ObjectDetection ('car', 'chair', 'cup', 'dog', 'handbag', 'sink', 'pizza')
q<sub>3</sub>| ObjectDetection ('car', 'chair', 'cup', 'dog', 'handbag', 'sink', 'pizza')&rarr; ObjectDetection ('person')
q<sub>4</sub>| ObjectDetection ('person')&rarr; ObjectDetection ('car', 'chair', 'cup', 'bottle', 'bed', 'cell phone', 'motorcycle')
q<sub>5</sub>| ObjectDetection ('car', 'chair', 'cup', 'bottle', 'bed', 'cell phone', 'motorcycle')&rarr; ObjectDetection ('person')
q<sub>6</sub>| ObjectDetection ('person')&rarr; ObjectDetection ('car', 'chair', 'cup', 'tv', 'bed', 'bench', 'sink')
q<sub>7</sub>| ObjectDetection ('car', 'chair', 'cup', 'tv', 'bed', 'bench', 'sink')&rarr; ObjectDetection ('person')
q<sub>8</sub>| ObjectDetection ('person')&rarr; ObjectDetection ('car', 'chair', 'bottle', 'bowl', 'handbag', 'book', 'bird')
q<sub>9</sub>| ObjectDetection ('car', 'chair', 'bottle', 'bowl', 'handbag', 'book', 'bird')&rarr; ObjectDetection ('person')
q<sub>10</sub>| ObjectDetection ('person')&rarr; ObjectDetection ('car', 'chair', 'dining table', 'book', 'surfboard', 'bird', 'vase')

## 3. Ten queries on the UCF101 dataset. 
### For the UCF101dataset, we randomly select ten queries with strong correlations.
Id|Queries
:-------------------------:|:-------------------------
q<sub>1</sub>| ActivityRecognition ('Archery', 'BalanceBeam', 'Basketball', 'BandMarching', 'BasketballDunk', 'Biking', 'BreastStroke', 'BenchPress', 'BoxingPunchingBag', 'BlowDryHair', 'Bowling', 'BabyCrawling', 'ApplyLipstick')&rarr; ObjectDetection ('chair', 'sports ball', 'dog', 'car', 'tv', 'horse', 'bicycle', 'skateboard', 'tennis racket', 'surfboard', 'bird')
q<sub>2</sub>| ActivityRecognition ('Archery, 'BalanceBeam', 'Basketball', 'BandMarching', 'Biking', 'BreastStroke', 'BrushingTeeth', 'BaseballPitch', 'BoxingPunchingBag', 'BoxingSpeedBag', 'Bowling', 'ApplyLipstick')&rarr; ObjectDetection ('chair', 'sports ball', 'dog', 'car', 'tv', 'horse', 'bicycle', 'skateboard', 'tennis racket', 'surfboard', 'bird')
q<sub>3</sub>| ActivityRecognition （'Archery', 'BalanceBeam', 'Basketball', 'BandMarching', 'Biking', 'BodyWeightSquats', 'BreastStroke', 'BrushingTeeth', 'BaseballPitch', 'Bowling', 'BabyCrawling'）&rarr; ObjectDetection ('chair', 'sports ball', 'dog', 'car', 'tv', 'horse', 'bicycle', 'skateboard', 'tennis racket', 'surfboard', 'bird')
q<sub>4</sub>| ActivityRecognition （'Archery', 'BalanceBeam', 'Basketball', 'BasketballDunk', 'BlowingCandles', 'Biking', 'BreastStroke', 'BrushingTeeth', 'BlowDryHair', 'BoxingSpeedBag'）&rarr; ObjectDetection ('chair', 'sports ball', 'dog', 'car', 'tv', 'horse', 'bicycle', 'skateboard', 'tennis racket', 'surfboard', 'bird')
q<sub>5</sub>| ActivityRecognition （'Archery', 'BalanceBeam', 'Basketball', 'BlowingCandles', 'BreastStroke', 'BrushingTeeth', 'BaseballPitch', 'BenchPress', 'BlowDryHair', 'BoxingSpeedBag', 'Bowling'）&rarr; ObjectDetection ('chair', 'sports ball', 'dog', 'car', 'tv', 'horse', 'bicycle', 'skateboard', 'tennis racket', 'surfboard', 'bird')
q<sub>6</sub>| ActivityRecognition （'Archery', 'Basketball', 'BandMarching', 'BasketballDunk', 'Biking', 'BodyWeightSquats', 'BreastStroke', 'BoxingPunchingBag', 'BoxingSpeedBag', 'Bowling', 'ApplyLipstick'）&rarr; ObjectDetection ('chair', 'sports ball', 'dog', 'car', 'tv', 'horse', 'bicycle', 'skateboard', 'tennis racket', 'surfboard', 'bird')
q<sub>7</sub>| ActivityRecognition （'Archery', 'BalanceBeam', 'BasketballDunk', 'BlowingCandles', 'BodyWeightSquats', 'BreastStroke', 'BaseballPitch', 'BoxingPunchingBag', 'BoxingSpeedBag', 'Bowling', 'BabyCrawling'）&rarr; ObjectDetection ('chair', 'sports ball', 'dog', 'car', 'tv', 'horse', 'bicycle', 'skateboard', 'tennis racket', 'surfboard', 'bird')
q<sub>8</sub>| ActivityRecognition （'Archery', 'Basketball', 'BandMarching', 'BasketballDunk', 'BlowingCandles', 'Biking', 'BrushingTeeth', 'BaseballPitch', 'BenchPress', 'Bowling'）&rarr; ObjectDetection ('chair', 'sports ball', 'dog', 'car', 'tv', 'horse', 'bicycle', 'skateboard', 'tennis racket', 'surfboard', 'bird')
q<sub>9</sub>| ObjectDetection（'chair', 'sports ball', 'dog', 'car', 'tv', 'horse', 'bicycle', 'skateboard', 'tennis racket', 'boat', 'cup'）&rarr; ActivityRecognition ('Archery', 'BalanceBeam', 'Basketball', 'BandMarching', 'BasketballDunk', 'BlowingCandles', 'BodyWeightSquats', 'BreastStroke', 'BrushingTeeth', 'BaseballPitch', 'BoxingPunchingBag', 'BoxingSpeedBag', 'BabyCrawling', 'ApplyLipstick')
q<sub>10</sub>| ActivityRecognition（'Archery', 'BalanceBeam', 'Basketball', 'BandMarching', 'BasketballDunk', 'BlowingCandles', 'BodyWeightSquats', 'BreastStroke', 'BrushingTeeth', 'BaseballPitch', 'BoxingPunchingBag', 'BoxingSpeedBag', 'BabyCrawling', 'ApplyLipstick'）&rarr; ObjectDetection ('chair', 'sports ball', 'dog', 'car', 'tv', 'horse', 'bicycle', 'skateboard', 'tennis racket', 'boat', 'cup')

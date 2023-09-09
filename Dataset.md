# Preparation
Below is a table of the list of Bengali musicians and music bands we are relying on preparing our dataset. We are updating the dataset on a continuous basis for the project. The target songs for each artist is around 20 so that we can at least have 1000 songs in our dataset.

New update: The dataset has been updated and stands at 300 songs.

| Pre 2000 | Link | Post 2000 | Link | Mixed | Link |
| --- | --- | --- | --- | --- | --- |
| Manna Dey | https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwi2p-evh9L_AhWRGlkFHcpkBb0QFnoECA4QAQ&url=https%3A%2F%2Fwww.indiankalakar.com%2Flyrics_bengali_songs_by_singer_MANNA_DEY_sid_325.html&usg=AOvVaw182eL_7PST6dhKfn2WO5Vf&opi=89978449 | Tahsan | https://lyrics71.net/artist/tahsan/ | Miles | https://banglaganlyrics.wordpress.com/tag/%E0%A6%AE%E0%A6%BE%E0%A6%87%E0%A6%B2%E0%A6%B8/ |
| Hemonto Mukherjee | https://lyricsbengali.in/album/best-of-hemanta-mukherjee-%E0%A6%B9%E0%A7%87%E0%A6%AE%E0%A6%A8%E0%A7%8D%E0%A6%A4-%E0%A6%AE%E0%A7%81%E0%A6%96%E0%A7%8B%E0%A6%AA%E0%A6%BE%E0%A6%A7%E0%A7%8D%E0%A6%AF%E0%A6%BE%E0%A6%AF%E0%A6%BC%E0%A7%87/ | Habib | https://www.indiankalakar.com/lyrics_bengali_songs_by_singer_HABIB_WAHID_sid_5829.html | Andrew Kishore | https://lyrics71.net/artist/andrew-kishore/ |
| Azam Khan | https://lyrics71.net/artist/azam-khan/ | Hridoy Khan | https://www.gdn8.com/search/label/Hridoy%20Khan?max-results=10 | Kumar Biswajit | https://lyrics71.net/artist/kumar-bishwajit/ |
| Kishore Kumar | https://lyricsbengali.in/artist/kishore-kumar-%e0%a6%95%e0%a6%bf%e0%a6%b6%e0%a7%8b%e0%a6%b0-%e0%a6%95%e0%a7%81%e0%a6%ae%e0%a6%be%e0%a6%b0/ | Minar | https://lyrics71.net/artist/minar/ |  |  |
|  |  | Chirkutt | https://lyrics71.net/artist/chirkutt/ | SI Tutul |  |
|  |  | Moving bappa majumdar to mixed |  | Sabina Yeasmin | https://lyrics71.net/artist/sabina-yasmin/ |
| Rabindranath Tagore | https://lyrics71.net/rabindra-sangeet-lyrics/ | Arnob | https://lyrics71.net/artist/arnob/ | Runa Laila |  |
| Kazi Nazrul Islam | https://lyrics71.net/nazrul-geeti-lyrics/ | Lalon | https://lyrics71.net/lalon-geeti-lyrics/ | Momtaz Begum | Done. |
|  |  | Pritom | https://genius.com/artists/Pritom-hasan | Nogor Baul (James) | https://lyrics71.net/artist/james/ |
|  |  | Topu | https://lyrics71.net/artist/topu/ | LRB (Ayub Bachchu) | https://bangla.band/all-lyrics/ |
|  |  | Artcell | https://lyrics71.net/artist/artcell/ | Warfaze | https://lyrics71.net/artist/warfaze/ |
|  |  | Black | https://lyrics71.net/artist/black/ | Sanjeeb Choudhury | https://www.top50songs.info/artist.php?artist=Sanjib%20Chowdhury&v= |
|  |  | Shunno | https://lyrics71.net/artist/shunno/ | Bappa Mojumder | [jiosaavn.com](http://jiosaavn.com/) |
|  |  | Meghdol | https://lyrics71.net/artist/meghdol/ | Nachiketa Chakraborty | [jiosaavn.com](http://jiosaavn.com/) |
|  |  | Aurthohin | https://lyrics71.net/artist/aurthohin/ |  |  |
|  |  | Shironamhin | https://lyrics71.net/artist/shironamhin/ |  |  |
|  |  | Arbovirus | https://lyrics71.net/artist/arbovirus/ |  |  |

# Heuristics
The genre in the dataset has been decided randomly and our listening preferences in the country. Pop and Rock are one of most recent and growing genres in the Bengali culture. We have Pop/ Modern genre to aim for songs that are modern and also has fast intrumental beats in the songs. Nachiketa is one of the phenomenal singers of Bengal, who has modern pop songs which were released before 2000s yet was ahead of his time. There is a column for Folk/Urban folk to capture the popular Lalon Sangeets and also songs that express a society's problem or current affairs such as politics(Nachiketa has songs in this regard).

We recently found another large music dataset on Kaggle with around 4000+ observations and 20+ categories for the music genre. So, we will slightly change our approach that is use the kaggle dataset for pre-training and use our newly created dataset for testing purposes, EDAs and some other tasks. For the kaggle dataset, there have been some changes from our side such as melting down the 20+ genre categories into top 10 categories for the purpose of classification, e.g. polligeeti, hason raja, vawaiya are now all folk categories.

# Resources
1. Bangla Music Dataset (using musical features and not lyrics) - https://www.kaggle.com/datasets/afifaniks/bangla-music-dataset
2. Initial source for collecting lyrics: https://lyrics71.net/
3. Because of limited collection of Lyrics71, we instead opted to use https://jiosaavn.com (<artist> bangla song lyrics site:jiosaavn.com)
4. We also have used wikipedia to see timeline of songs, for instance - https://en.wikipedia.org/wiki/Bappa_Mazumder
5. Kaggle song lyrics (2018) - https://www.kaggle.com/datasets/shakirulhasan/bangla-song-lyrics [Ahmed, Shafi, et al. "Bangla music lyrics classification." Proceedings of the 2022 8th International Conference on Computer Technology Applications. 2022.]
6. 4k Kaggle dataset scratch ntbk - https://docs.google.com/spreadsheets/d/e/2PACX-1vTlgIRDF8cHo6DuCAztKIYSKDdYkYo1CjraoIOPdR9hWUjT6mq2ute3rEC9YYGEPKiKIHjHk3MA1JZO/pub?gid=1889561266&single=true&output=csv
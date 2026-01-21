# Music Recommendation System

A content-based music recommendation system that suggests similar songs based on genre, artist, and track name using TF-IDF vectorization and cosine similarity.

## Features

- **Data Visualization**: Explore the top 10 genres and artists in the dataset
- **Content-Based Filtering**: Get song recommendations based on combined features (genre, artist, track name)
- **TF-IDF Vectorization**: Uses text features to create meaningful song representations
- **Cosine Similarity**: Measures similarity between songs to provide accurate recommendations

## Requirements

```bash
pandas
numpy
scikit-learn
matplotlib
seaborn
```

## Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/music-recommendation-system.git
cd music-recommendation-system
```

2. Install required packages:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

3. Place your dataset file `tcc_ceds_music.csv` in the `content/` directory

## Dataset

The system expects a CSV file with the following columns:
- `track_name`: Name of the song
- `artist_name`: Name of the artist
- `genre`: Music genre

## Usage

Run the main script:
```bash
python main.py
```

The script will:
1. Load and display the first few rows of the dataset
2. Generate visualizations for top genres and artists
3. Build a recommendation model using TF-IDF and cosine similarity
4. Provide 10 song recommendations similar to "sunshine, lollipops and rainbows"

### Getting Recommendations for Different Songs

Modify the example in `main.py`:
```python
recommended_songs = get_recommendations('your_song_title', data, cosine_sim, top_n=10)
print(recommended_songs[['track_name', 'artist_name', 'genre']])
```

## How It Works

1. **Feature Engineering**: Combines genre, artist name, and track name into a single text feature
2. **TF-IDF Vectorization**: Converts text features into numerical vectors
3. **Similarity Calculation**: Computes cosine similarity between all songs
4. **Recommendation**: Returns the top N most similar songs based on similarity scores

## Example Output

```
Top 10 Recommended Songs:
   track_name              artist_name         genre
1  Song Name 1            Artist 1            Pop
2  Song Name 2            Artist 2            Rock
...
```

## Visualizations

The script generates three visualizations:
- Top 10 genres by count
- Top 10 artists by number of songs
- Recommended songs for the selected track

## Contributing

Feel free to fork this project and submit pull requests for any improvements!

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Dataset: TCC CEDS Music Dataset
- Built with scikit-learn, pandas, and matplotlib

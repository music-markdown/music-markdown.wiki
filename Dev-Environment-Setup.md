```sh
# Clone markdown-it-music repo
git clone git@github.com:music-markdown/markdown-it-music.git

# Install dependencies
cd markdown-it-music
npm install
cd ..

# Clone music-markdown
git clone git@github.com:music-markdown/music-markdown.git

# Install dependencies
cd music-markdown
npm install
        
# Link local markdown-it-music repo into music-markdown
npm link ../markdown-it-music

# Start the dev server
npm start
```

GitHub rate limits API requests. You can bypass this by using a personal GitHub generated API access token. For further details, see [link](https://github.com/music-markdown/music-markdown/pull/50#issue-259797663).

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
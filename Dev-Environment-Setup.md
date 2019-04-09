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

GitHub rate limits API requests. You can bypass this by using a personal GitHub generated API access token.

Steps to start using a personal access token:

1. Navigate to your [personal access token settings](https://github.com/settings/tokens)
2. Click "Generate new token"
3. Type a Token description, like "Music Markdown"
4. Check "repo"
5. Click "Generate token"
6. Copy the generated token
7. Go to [Music Markdown](https://music-markdown.github.io/)
8. Open the developer tools (View -> Developer -> Developer Tools)
9. Open the console
10. Type the command – replace `<paste your token>` with the token you generated:

        localStorage.setItem('music-markdown:github_token', '<paste your token>')

11. Profit!


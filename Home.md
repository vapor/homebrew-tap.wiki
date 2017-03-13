1. Clone Repo
2. Update Version tag at top of `toolbox.rb`
3. Run `brew install toolbox.rb` you should get output like this:

```
Error: SHA256 mismatch
Expected: eba6b9e9bbb77706dd1fa1302f344f9215f6e66846f9d38a4f700bed8f447e29
Actual: 161a748553fe0f23375b9812faa0e8e29d33527d1f17d7021089a890df72bc8c
Archive: /Users/tanner/Library/Caches/Homebrew/toolbox-1.0.7.tar.gz
To retry an incomplete download, remove the file above.
```

4. Change hash in `toolbox.rb` to `Actual` hash from readout above

5. Make PR into Master

6. Tag as same tag number
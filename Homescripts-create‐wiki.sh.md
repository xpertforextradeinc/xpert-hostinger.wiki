Welcome to the xpert-hostinger wiki!
#!/bin/bash

# Clone wiki repo
git clone https://github.com/xpertforextradeinc/xpert-hostinger.wiki.git
cd xpert-hostinger.wiki

# Create pages (paste content from above)
cat > Home.md << 'EOF'
[Paste Home. md content here]
EOF

cat > Getting-Started.md << 'EOF'
[Paste Getting-Started.md content here]
EOF

# ...  repeat for all pages ...

# Commit and push
git add . 
git commit -m "docs: initialize wiki structure"
git push origin master

cd ..
rm -rf xpert-hostinger. wiki
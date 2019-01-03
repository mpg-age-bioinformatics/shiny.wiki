The repos were moved on the 03.01.2019.

```
#!/bin/bash

cd ${HOME}

git clone git@github.com:mpg-age-bioinformatics/shiny.git shiny
git clone --single-branch --branch dev git@github.com:mpg-age-bioinformatics/shiny.git shiny-dev

cd shiny-dev
rm -rf $(ls -d */)
git add -A .
git commit -m "clean"
git push

cd ~/

for f in VennDiagram cellplot david dendogram heatmap mds pca scatterplot tsne ;
    do cd ${HOME} && \
    cp -r shiny shiny-${f} && \
    cd shiny-${f} && \
    rm -rf $(ls | grep -v ${f}) && \
    git remote set-url origin git@github.com:mpg-age-bioinformatics/shiny-${f}.git #&& \
    mv ${f}/* . && \
    rm -rf ${f} && \
    git add -A . && \
    git commit -m "clean and move" && \
    git gc && \
    git gc --aggressive && \
    git prune && \
    git push -u origin master && \
    cd ${HOME}/shiny-dev && \
    #git rm -r --cached ${f} && \
    git submodule add git@github.com:mpg-age-bioinformatics/shiny-${f} ${f}
    git add .
    git commit -m ${f}
    git push
done
exit

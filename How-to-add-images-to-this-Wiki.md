To add images (diagrams, schemes, etc.), we created an **`./images`** directory with subdirectories for each module + a common directory (now there is only a logo)

To access this directory do as follows:

**1. Clone** this Wiki to your local repository using command:

`git clone https://github.com/ITA-Dnipro/CompilerWebApp.wiki.git`

or pull it, if you have already cloned one:

`git pull https://github.com/ITA-Dnipro/CompilerWebApp.wiki.git`


2. In the local repository, **copy pictures** to a specific directory in **`./images`** directory (for example, `./images/compiler`)

3. **Send everything to remote Wiki** on *github* using command:

```
git add .
git commit -m "Add images folder to Wiki"
git push origin master
```

4. After that, you can **insert images**, for example, like this:

```
! [CompilerWebApp_logo] (images / common / cw-logo.png)
```

or if you want to **customize image's view** (`width` for instance), please, use HTML-code:

```
<img src="images/common/cw-logo.png" alt="drawing" width="500" align="right" />
```

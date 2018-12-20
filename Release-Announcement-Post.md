## Maintainence Links ##
* [x] [Snapcraft Forums](https://forum.snapcraft.io/t/xmlstarlet-command-line-xml-toolkit/9088)
* [ ] [PTT #Linux](http://term.ptt.cc)
* [ ] [Ubuntu Forums](https://ubuntuforums.org)
* [ ] [Ubuntu 正體中文社團](https://www.facebook.com/groups/ubuntu.zh.hant)
* [ ] [Ubuntu 正體中文站](https://www.ubuntu-tw.org)

## English ##
![Application Logo](https://cdn.staticaly.com/gh/Lin-Buo-Ren/xmlstarlet-snap/a8840e51/snap/gui/xmlstarlet.adapted.png)

After a day of development and testing, I am thrilled to announce that the unofficial packaging work of the XMLStarlet Command Line XML Toolkit has finally reached the release point.

<https://snapcraft.io/xmlstarlet>

XMLStarlet Command Line XML Toolkit is a set of command line utilities (tools) which can be used to transform, query, validate, and edit XML documents developed by Mikhail Grushinskiy et. al., it can be used to, for example, removing unwanted XML nodes from an SVG image, and many other use cases.

The main motivation of snapping XMLStarlet Command Line XML Toolkit is that I've been using it in several of my development tools such as [Clean Filter for SVG](https://github.com/Lin-Buo-Ren/Clean-Filter-for-SVG) and [Clean Filter for XML](https://github.com/Lin-Buo-Ren/Clean-Filter-for-XML).  It is also a handy target for practicing `build-snaps`, which is a special variant of snaps that provides necessary development files for building snaps.  This snap currently ships xml(2.9.3) and xslt(1.1.28) libraries from Ubuntu 16.04, but may switch to a newer upstream release in the future.

We are currently contacting the upstream for the possibility of transferring the work to them, however, a problem is that they host the code at SourceForge but not GitHub, the mirror feature on Launchpad may be helpful in this case.

### How to install ###
#### In a terminal ####
    # Install the snap package #
    sudo snap install xmlstarlet
    
    # Connect the snap to optional security confinement interfaces #
    ## For accessing files under `/mnt` or `/media` ##
    sudo snap connect xmlstarlet:removable-media
    
    # Launch the application #
    xmlstarlet --help
    
    ## If you have another existing XMLStarlet installation ##
    snap run xmlstarlet --help
    
    xmlstarlet.xml --help
    
    ## After running `sudo snap alias xmlstarlet.xml xml` to create a command alias ##
    xml --help


#### The graphical way ####
[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/xmlstarlet)

### Related links ###
* Packaging recipe source code  
  <https://github.com/Lin-Buo-Ren/xmlstarlet-snap>
* Upstream project  
  <http://xmlstar.sourceforge.net>

### Support ###
Please refer our project's issue tracker  
<https://github.com/Lin-Buo-Ren/xmlstarlet-snap/issues>

or create a new topic under the `snap` category in the Snapcraft Forums  
<https://forum.snapcraft.io>

### Join Snapcrafters ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>

## Taiwanese Chinese ##
經過數週的開發與測試，我很高興地宣佈[Project]的非官方Snap軟體包的打包工作已經告一段落。

https://snapcraft.io/_snap_name_

[Project]是一個由[Lead Developer]等人所開發的[Project Summary]，[insert introduction here]。

[Motivation of snapping the application]。[Additional information about the snap]。

我們目前正在讓這份成果貢獻至[Project]上游，應在近期內就會有結果，敬請[一同關注]()！

### 如何安裝 ###
```
# 安裝Snap軟體
sudo snap install _snap_name_

# 將Snap軟體連接到選用界面
## removable-media：用於存取位於 `/media/*` 與 `/run/media/*` 中的Git版控庫
sudo snap connect _snap_name_:removable-media
```

### 相關連結 ###
* 打包食譜來源碼  
  <https://github.com/_repo__owner_id__/_repo__id__>
* 上游專案  
  <https://example.com/upstream-project-url>

### 支援 ###
請參閱本專案的議題追蹤系統  
<https://github.com/_repo__owner_id__/_repo__id__/issues>

或是到 Snapcraft 論壇的 snap 主題類別中建檔新主題  
<https://forum.snapcraft.io>

### 成為 Snapcrafters 的一份子 ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>

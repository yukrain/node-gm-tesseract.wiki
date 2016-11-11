### Tesseract训练
#### 1.大体流程 
- 安装jTessBoxEditor -> 获取样本文件 -> Merge样本文件 –> 生成BOX文件 -> 定义字符配置文件 -> 字符矫正 -> 执行批处理文件 -> 将生成的traineddata放入tessdata中

#### 1.1 安装jTessBoxEditor

- 下载jTessBoxEditor，地址https://sourceforge.net/projects/vietocr/files/jTessBoxEditor/
- 安装JRE（Java Runtime Environment，Java运行环境）
- 解压后得到jTessBoxEditor

#### 1.2 获取样本文件
#### 1.3 转化为tif\tiff格式


 

#### 1.4 Merge样本文件
打开jTessBoxEditor，Tools->Merge TIFF，将样本文件全部选上，并将合并文件保存为num.font.exp0.tif

#### 1.5 生成BOX文件
打开命令行并切换至num.font.exp0.tif所在目录，输入，生成文件名为num.font.exp0.box

```
	tesseract num.font.exp0.tif num.font.exp0 batch.nochop makebox
	【语法】：tesseract [lang].[fontname].exp[num].tif [lang].[fontname].exp[num] batch.nochop makebox  

```

lang为语言名称，fontname为字体名称，num为序号；在tesseract中，一定要注意格式。

#### 1.6 定义字符配置文件
在目标文件夹内生成一个名为font_properties的文本文件，内容为
```
	font 0 0 0 0 0  
	【语法】：<fontname> <italic> <bold> <fixed> <serif> <fraktur>  
```


fontname为字体名称，italic为斜体，bold为黑体字，fixed为默认字体，serif为衬线字体，fraktur德文黑字体，1和0代表有和无，精细区分时可使用。

#### 1.7 字符矫正
打开jTessBoxEditor，BOX Editor -> Open，打开num.font.exp0.tif；矫正<Char>上的字符，记得<Page>有好多页噢！

 

修改后记得保存。

#### 1.8 执行批处理文件 go.sh


#### 1.9 复制文件
将生成的traineddata放入tessdata中
最后将num.trainddata复制到Tesseract-OCR中tessdata文件夹即可。


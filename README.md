# 《醫略抄》（丹波雅忠，千葉大學附屬圖書館亥鼻分館，國書 300054992） / Iryakushō — A Japanese Medical Compendium in Classical Chinese (1796)

《醫略抄》傳為丹波雅忠撰。千葉大學所藏寬政八年（1796）聿修堂本收丹波元簡的刊序、作者傳及編至五十二的目錄。正文依題徵引舊籍，含產科與小兒諸條。雙行校語、片假名旁訓和朱筆句讀可用來研究江戶時代如何校讀早期漢文醫書。

全冊 40 幅均可定位原圖，提供逐欄本、漢文閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Iryakushō, attributed to Tamba no Masatada, arranges excerpts from older medical writings under headings that include childbirth and childhood illnesses. The 1796 Isshūdō edition at Chiba University includes a publisher’s preface by Tamba Motoyasu, a biography and a contents list numbered to 52. Paired lines of commentary, katakana glosses and red punctuation document how readers and editors approached earlier medical texts in Edo Japan.

All 40 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25432549) · [系列 DOI](https://doi.org/10.5281/zenodo.25432431) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054992) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054992/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054992-iryakusho)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 003 起為刊序，005 末署丹波元簡。006 起為丹波雅忠傳，008 有序，009 至 010 右面為目錄。010 右末欄起正文，037 為正文末，038 有跋及刊記。
- 目錄的上下兩格合為一欄，正文雙行小字依所在欄位錄入。008 幅的八個空框按原刻保留。030 右四、031 右一、032 左七及 033 右五各有一組兩符，跨兩欄，計為一組。詳見幅註。

〖 〗為暫讀，008 的 □ 是原刻空框，030–033 為符形占位，其他 □ 為未辨，〔 〕內為小字或旁訓，｜分隔雙行。閱讀本保留可辨句讀，不補現代標點。書眉、藏印及朱筆見幅註。 共 585 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

The preface starts at 003, the biography at 006 and the contents at 009. The main text begins at the end of 010 R and concludes at 037. See 038 for the imprint. Each square at 008 represents a printed empty frame. At 030–033 it stands for a graphic sign. Elsewhere it marks a missing reading.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 522 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 102 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 103 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。逐欄本標示小字、旁訓和可辨句讀。目錄每欄從上段讀到下段，雙行小注從右讀到左。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The column text marks small print, glosses and visible punctuation. Each contents column runs from the upper to the lower register. Paired notes read from right to left.</p>

## Notes

<p>千葉大學藏 74395。刊序末署寬政七年（1795），第 038 幅刊記為翌年。原印空框與未辨字分開標示。原圖僅供連回核對。僅供歷史研究。</p><p>Source DOI 10.20730/300054992, shelfmark 74395. The preface is dated 1795 and the imprint at frame 038 is dated 1796. Printed blank frames are distinguished from illegible characters. Images are linked only. For historical research.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《醫略抄》（丹波雅忠，千葉大學附屬圖書館亥鼻分館，國書 300054992） / Iryakushō — A Japanese Medical Compendium in Classical Chinese (1796)*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25432549

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054992-iryakusho/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).

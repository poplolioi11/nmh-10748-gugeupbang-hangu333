# 《救急方》구급방（朝鮮時代抄本，韓國國立韓文博物館，한구 333） / Gugeupbang — A Korean Manuscript on Emergency Care in Hangul and Hanja

《救急方》（구급방）是韓國國立韓文博物館所藏的朝鮮時代醫學抄本，館方推定為十八世紀，撰者未詳。書中以漢字和舊諺文混寫，從頭、面、耳等部位編排病目，也收傷損與急症。目錄中的編號、正文旁寫與卷末雜記，可供研究醫學知識的分類、韓語書寫與抄本流傳。

全冊 128 幅附原圖連結，提供逐欄及閱讀用 TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐幅回圖裁定，附校訂紀錄。舊諺文與行草有疑讀，未經人工全文校訂。

Gugeupbang (구급방) is an anonymous Joseon medical manuscript at the National Hangeul Museum, tentatively dated by the museum to the eighteenth century. Headings on parts of the body, injuries and urgent illness appear alongside passages in historical Hangul and Hanja. The numbered contents, marginal writing and additional inscriptions document how medical knowledge was organised and copied in Korea.

The dataset links all 128 frames to their scans. It includes column and reading texts, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the scans, with a decision log. Historical spellings and cursive hands remain uncertain. No full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25424310) · [系列 DOI](https://doi.org/10.5281/zenodo.25422630) · [書誌](https://archives.hangeul.go.kr/ko/M000000591/archv/ot/view?rcrdId=10748) · [館藏資料](https://archives.hangeul.go.kr/ko/M000000591/api/archv/ot/view?rcrdId=10748) · [GitHub](https://github.com/poplolioi11/nmh-10748-gugeupbang-hangu333)

## 閱讀與查證 · Reading and verification

[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 第 3 至 6 幅為目錄。第 3 幅下排另有後段條目，第 6 幅下排可見七六後直接接七八，按所見留存。
- 第 7、8 幅雜書含題字與背透，另見幅註。正文自第 9 幅起。第 127 幅有續文和雜寫，館方此幅為 1172 × 1500 像素。
- 〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字，｜分隔雙行。閱讀本用括號合讀小字。保留舊諺文，不轉寫為現代韓語，不補現代標點。 共 1269 個轉錄單位。例「009R01」是第九幅從右起第一欄。R 代表本幅單頁，目錄按項編號。閱讀版分段僅供定位，請用能顯示古韓文字母的字型閱讀 TXT。

The contents occupy frames 003–006. See 007–008 for additional writing and 009–127 for the main text. R denotes the single page in each image. Adjacent-page slivers are excluded. For archaic syllables use a font supporting Old Hangul.

- [分區索引](regions.tsv) 以每幅縮覽圖左上為原點，x、y、w、h 為估計像素座標及寬高。按 view_width、view_height 及原圖比例換算。分區可疊合。
- [small-text.tsv](small-text.tsv) 列 184 段小字。start、end 為逐欄 Unicode 碼位，從零起算，含括號，終點不含。
## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 906 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 864 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links the museum record and each source image. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>分開保存兩份 AI 讀稿，逐幅核對原圖、記錄異讀與裁定。依原目次分項，正文按直欄自右至左。舊諺文以可編碼字母或音節表示，未改寫為現代韓語。區分透印、鄰頁露邊及附加墨跡，疑字與未辨處請查原圖。</p><p>Two separate AI readings were checked against the scans, retaining variants and editorial decisions. Contents entries and columns follow the manuscript. Historical Hangul is retained where legible, including conjoining jamo. Marginal writing is distinguished from show-through and fragments of adjacent pages.</p>

## Notes

<p>국립한글박물관 소장, 구급방(필사본), 한구 333, OT2019-S027-F01-T0010. 공공누리 제1유형(출처표시). 원본을 전사하고 편집함. 第 127 幅原圖解析度較低。館方影像未附。資料僅供歷史研究。</p><p>National Hangeul Museum, Hangu 333. Korea Open Government License Type 1 (attribution). The transcription is an editorial adaptation. No scans are included. The date is a catalogue estimate. Historical material only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《救急方》구급방（朝鮮時代抄本，韓國國立韓文博物館，한구 333） / Gugeupbang — A Korean Manuscript on Emergency Care in Hangul and Hanja*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25424310

請透過 [GitHub Issues](https://github.com/poplolioi11/nmh-10748-gugeupbang-hangu333/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).

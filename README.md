# Nextflow_example <img src="https://th.bing.com/th/id/ODF.1NNs-O0MHa81h0KazfYjIQ?w=32&h=32&qlt=91&pcl=fffffa&o=6&cb=thwsc4&pid=1.2" alt="Nextflow_logo" width="35" height="35">
Nextflow作為新興的生物資訊分析流程框架，近年在國外已經有許多應用，像是Illumina的Dragen平台就支援使用Nextflow編寫分析流程，整合Dragen CLI套件。
然而，目前臺灣使用Nextflow作為開發工具的使用者尚在少數，目前的教學文也以英文為大宗，為了幫助中文使用者認識Nextflow這個語言，順便也當作我自己的筆記記錄在工作場域上實際使用到的小技巧，所以建立了這個專案，希望可以透過一些簡單的範例讓大家了解使用Nextflow有哪些優點。

## Nextflow 特色
Nextflow的特色大概有以下幾點：
1. 簡單易用
2. 平行處理
3. 資源整合
4. 版本控管

下面就分別介紹實際使用時這四點可以怎麼幫助服務流程的進行

### 1. 簡單易用  
  Nextflow是基於Groovy這個程式語言演變而來的，而Groovy又是從Java演變而來(也就是說Nextflow是Java的孫子?)，會寫Java或R想上手Nextflow不會太難，Nextflow也支援很多Java或Groovy的套件，十分方便。
  
  除了語法的相似性，我會說讓Nextflow簡單易用的原因是因為他的語法很符合開發專案的「思考邏輯」。一般來說，一個好的專案並非一開始就從第一個功能的第一行開始從頭寫到尾；相反的，實務上可能要配合維護、擴充、認證等因素，需要把一個完整的流程拆分成不同的小功能小模組，並事先定義好每個模組之間的資料流要怎麼傳遞，每個功能預期的input/output有哪些，最後才會來想實作邏輯。也因此，在Nextflow的程式架構中有2個重要的元素：process和workflow，在這兩種元素中都要依序定義input、output、主要邏輯這三部分(兩者語法略有差異)。若在開發上可以秉持著這個原則，相信很快就能上手Nextflow，我自己就是在1個月內從完全不懂Nextflow到重構一個完整的pipeline。

### 2. 平行處理
  不像Python需要import threading或multiprocessing才能使流程平行化，Nextflow原生語法就植入了平行化的概念，只要用channel的物件就可以把要平行化處理的input data打包起來，每個process允許的最大分支數量與每個分支可使用的cpu數設定也超簡單，只要一開始在process內設定好，主流程就可以用很乾淨的形式寫完，看了就讓人神清氣爽。

### 3. 資源整合
  這裡的資源整合可以分成兩塊來說。
  第一塊是跟其他程式語言的整合。實務上很常碰到前人開發的專案已經很完整，累積了很多程式碼，但是設計初期並沒有考慮通量的問題，導致後期服務量增加時，雖然可以更新硬體資源，但軟體端跟不上，仍是使用單一程序在運算，浪費運算效能，要重構原有程式碼加上平行化所需的工又很大，這時只要使用Nextflow就可以很輕易的把原有的程式做打包，因為Nextflow的主流程可以無痛撰寫shell script，只要寫上shell執行各個程式碼的語法就可以完成平行化處理。比較會遇到的問題是原有程式的參數都是寫死的，擴展性很差，即使可以平行化也很難快速應用到其他專案，解法就是把重要的參數變數化，透過system argument或config檔的形式匯入參數，方可解決此問題。
  第二塊是跟硬體資源的整合。Nextflow原生就能支援在容器化的環境(像是docker)執行程式，這意味著你可以建立少少的通用型container就可以提供不同的服務使用，比如一個專門跑variant calling的container就可以跟專門用matplotlib畫圖的container分開。另一種情境是，當你有一個專案在更新後使用不同版本的Python，如果一開始有將Python版本變數化，那只要建立好新的Python container一次，並修改Python版本就可以完成轉換，不需要將所有的containers都更新。
  
### 4. 版本控管
  Nextflow還整合的Git的功能，可以讀取Git的Commit ID或Tag，只要分析時記錄這些資訊，當久遠的以後客戶想要重新分析舊的case時，就可以很快找到當時使用的專案版本，快速再現實驗結果。Nextflow還可以串聯某些提供Git服務的平台(像是GitHub, GitLab)，讓使用者可以集中管理repo，是很簡單卻實用的功能。

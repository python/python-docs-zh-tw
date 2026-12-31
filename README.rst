=======================================
Python 官方說明文件臺灣繁體中文翻譯計畫
=======================================

.. image:: https://badgen.net/badge/chat/on%20Discord/blue
   :target: https://discord.gg/44XheGXhWH
   :alt: Join Chat on Discord

這是 Python 3.15 官方說明文件的臺灣繁體中文（zh_TW）翻譯。

翻譯之前，請務必詳讀並同意\ `授權與 License`_。參與方式請參考\ `參與翻譯`_。

你可以在 https://python.github.io/python-docs-zh-tw/ 瀏覽目前翻譯的成果。

想問問題、認識翻譯同好，歡迎加入 Discord 頻道 `discord.gg/44XheGXhWH`_

.. _discord.gg/44XheGXhWH: https://discord.gg/44XheGXhWH

.. contents:: **目錄 Table of Contents**

授權與 License
==============

以下為 Documentation Contribution Agreement，說明文件貢獻協議，請在貢獻以前\
務必詳讀以下內容。原文後附有中文翻譯，但譯文不保證完全正確，請以原文為準。

Documentation Contribution Agreement
------------------------------------

NOTE REGARDING THE LICENSE FOR TRANSLATIONS: Python's documentation is
maintained using a global network of volunteers. By posting this
project on Transifex, GitHub, and other public places, and inviting
you to participate, we are proposing an agreement that you will
provide your improvements to Python's documentation or the translation
of Python's documentation for the PSF's use under the CC0 license
(available at
https://creativecommons.org/publicdomain/zero/1.0/legalcode). In
return, you may publicly claim credit for the portion of the
translation you contributed and if your translation is accepted by the
PSF, you may (but are not required to) submit a patch including an
appropriate annotation in the Misc/ACKS or TRANSLATORS file. Although
nothing in this Documentation Contribution Agreement obligates the PSF
to incorporate your textual contribution, your participation in the
Python community is welcomed and appreciated.

You signify acceptance of this agreement by submitting your work to
the PSF for inclusion in the documentation.

中文翻譯
~~~~~~~~

請注意此予翻譯專案的授權：Python 的說明文件是以全球的志工社群來維護。透過張貼\
此專案在 Transifex、GitHub 以及其他公眾場合，以及邀請你參與，我們向你提出一個\
協議：你必須將你對於 Python 說明文件或是 Python 說明文件翻譯的貢獻以 CC0\
（請參考 https://creativecommons.org/publicdomain/zero/1.0/legalcode/
）的方式授權給 PSF 使用。你可以公開地聲明你所貢獻翻譯的部分，並且如果你的翻譯被 PSF
採用，你可以（但並不須要）送出一個修改，其包含在 Misc/ACKS 或是 TRANSLATORS
檔案裡增加合適的注釋。雖然這個說明文件貢獻協議並沒有說明 PSF 有義務納入你的\
文本貢獻，你在 Python 社群的參與是受歡迎且受感激的。

你在對 PSF 送出說明文件貢獻的同時，即表示同意上述的協議。


參與翻譯
========

關於 po (Portable Object) 檔
-----------------------------

此為所需翻譯的文字檔，副檔名為 ``.po``，不同語系就會有一個 po 檔。主要內容為翻譯的參考原始字串 (*msgid*)，\
及需要填入的翻譯字串 (*msgstr*)。有時你會看到 ``#, fuzzy`` 的註記，它代表此翻譯字串需要校閱。

翻譯流程
------------

**請注意**: 以下基於 ``make`` 的便捷指令僅能運作於 Unix 系統上（無法使用並不影響主要翻譯流程），\
其他作業系統的使用者在翻譯後可考慮改於 `GitHub Codespace <https://github.com/features/codespaces>`_ 上呼叫 ``make`` 指令。
（參考 `project wiki 頁面 <https://github.com/python/python-docs-zh-tw/wiki/使用-Codespace-開發與預覽頁面>`_）

事先需要有
~~~~~~~~~~

- 一個 `GitHub 帳號 <https://github.com/join>`_
- `安裝好 git <https://help.github.com/articles/set-up-git/>`_\ （Windows
  上請參考 https://gitforwindows.org/）
- 一個 ``.po`` 檔的編輯器。推薦使用 `Poedit <https://poedit.net>`_，若熟悉 po 檔用一般文字編輯器亦可。
- 參考 `uv Installation <https://docs.astral.sh/uv/getting-started/installation/>`_ 安裝 uv，以便在本機端預覽翻譯成果。
- macOS 的使用者還需要先利用 `homebrew <https://brew.sh/index_zh-tw>`_ 安裝 gettext，屆時 Sphinx 會使用到。

  .. code-block:: bash

    brew install gettext
    brew link gettext --force

- 安裝 pre-commit 自動在 commit 時檢查 ``.po`` 檔格式。

  .. code-block:: bash

    pip install pre-commit
    pre-commit install

在進行任何動作以前，你必須在 GitHub 上 fork 此專案（按下右上角的 ``Fork``
按鈕），這樣會把整個專案複製一份到你的 GitHub 帳號底下，你可以對這個 fork
進行修改。

第一次貢獻以前（還沒有 clone 過）
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

請在 terminal 裡依照以下步驟：

.. code-block:: bash

  # 用 git clone 將你的 fork 下載到本機端
  git clone git@github.com:<你的 GitHub 帳號>/python-docs-zh-tw.git

  # 進入 clone 下來的資料夾裡：
  cd python-docs-zh-tw/

  # 將 python/python-docs-zh-tw 設為 upstream remote
  git remote add upstream https://github.com/python/python-docs-zh-tw.git

每一次翻譯時
~~~~~~~~~~~~

請遵照以下步驟（`GitHub Flow`_）：

.. _GitHub Flow: https://guides.github.com/introduction/flow/
.. _GitHub PR 文件: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request#creating-the-pull-request

首先，`新增一個 issue <https://github.com/python/python-docs-zh-tw/issues>`_\
，如：「翻譯 library/math.po」，讓大家知道你正在翻譯這個檔案。待翻譯文件清單請參考\
`此頁面 <https://github.com/python/python-docs-zh-tw/wiki/各檔案翻譯進度清單>`_。

接著在 terminal 裡按照以下步驟：

1. 基於最新版本的 ``upstream/3.15`` 開啟一個 branch，現在假設我們想要翻譯 library/math.po \
   所以把這個 branch 叫做 ``library/math``：

   .. code-block:: bash

      git fetch upstream
      git checkout -b library/math upstream/3.15

2. 接著就可以開始翻譯（翻譯時可參考\ `翻譯守則`_），你可以手動開啟 Poedit 應用程式再選 \
   library/math.po 檔案打開

3. 填入中譯內容並存檔以後，執行以下列指令編譯輸出完整文件，以確保你的修改沒有 reST 的語法錯誤或警告：


   .. code-block:: bash

       make all


   或者只想快速檢查是否有 reST 語法錯誤：

   .. code-block:: bash

       make lint


   確保輸出中沒有任何警告訊息。

   在 ``make all`` 後，可以使用 ``make build`` 來只對單一 po 檔進行編譯，可以節省較多的時間：

   .. code-block:: bash

       make build library/math.po

   如果你還沒有執行\ `維護、預覽`_\ 的 clone CPython 的動作，此指令會自動幫你 clone CPython，\
   並且會使用 Sphinx 幫你檢查 reST 語法錯誤，我們盡量保持沒有 warning \
   的狀態，因此如果有出現 warning 的話請修復它。另外也記得檢查是否符合\
   `翻譯守則`_

4. 輸出的文件會被放置在你的本地端 CPython clone（見\ `維護、預覽`_\ 段落的圖示）\
   底下的 ``Doc/build/html``，可以使用 `http.server` 或其他靜態網頁伺服器即可以預覽成果。

   .. code-block:: bash

       cd ../cpython/Doc/build/html
       python3 -m http.server

   你也可以執行下列指令請瀏覽器打開編譯出來的文件\
   以確認整份文件的語意通暢（翻譯別的檔案時將 library/math 換成別的檔名）：

   .. code-block:: bash

       open ../cpython/Doc/build/html/library/math.html

5. 檢查完畢後，即可以將你的翻譯 commit 起來，請使用明確的 commit message：

   .. code-block:: bash

       git add library/math.po
       git commit -m "Working on library/math.po"

6. 將你的修改 push 到你的 GitHub clone 上。為了簡單，我們可以用 ``origin HEAD``
   來告訴 git 我們將修改 push 到 origin，branch 則和本機端的 branch 名稱一樣：

   .. code-block:: bash

       git push origin HEAD

7. 這時候你就可以打開一個 pull request 了：請打開\ `此專案的 GitHub 頁面 <https://github.com/python/python-docs-zh-tw>`_，\
   你會看到一個「Compare & Pull Request」按鈕，按下它就可以對此專案發送一個 pull request（參考 `GitHub PR 文件`_）。

8. 如果有人在 GitHub 上 review 了你的 pull request，並且你想要修改你的內容，\
   那麼（如果你切換到了別的 branch 上）你要先切換回到你的 branch 上：

   .. code-block:: bash

       git checkout library/math

   接著修改你要修正的問題，並再次 commit、push：

   .. code-block:: bash

       git add library/math.po
       git commit -m "fix(library/math): resolve review comments"
       git push origin HEAD

這整個流程裡有幾件事情值得注意：

- 從 upstream（我們的主要 GitHub repo）做 fetch 的動作
- 對 origin（你的 fork）做 push
- 永遠不對 ``3.15`` branch 進行修改，請保持讓這個 branch 唯讀，可以避免掉很多問題。

要翻譯哪些東西
--------------

主要是填入翻譯字串 (*msgstr*) 以及更新有標記為 ``#, fuzzy`` 的字串。

其中最簡單的貢獻方式就是更新 *fuzzy entries*，讓曾經翻譯的內容保持與最新版本的文件
同步。請參考\ `尋找有翻譯過但需校閱的 fuzzy entries`_ 段落。

此外，目前的目標為完成 **Tutorial** 的翻譯，因此在 ``tutorial/`` 底下的所有
po 檔皆為首要的翻譯對象。你也可以幫忙校對已經翻譯過的內容。


翻譯守則
========

#. 譯文應兼顧前後文大意，在翻譯一份文件前請務必熟讀該文件的原文。

#. 中文句使用全形標點符號；英文句維持半形的標點符號。

   例如：「」（）、，。

   例如：Python is supported by Python Software Foundation (PSF).

#. 中英文交雜時要插入空白；符號英文間不用。

   例如：使用 CPU 運算、使用「CPU」運算

#. 專有名詞應該參考\ `術語表 Glossary`_ 裡的翻譯方式。

#. 專有名詞可以選擇不翻譯。

   例如：CPU、Unicode

#. 在翻譯名稱不常用或不確定的情形，宜用括號註解或直接保留原文。單頁只要首次\
   出現有註解即可。

   例如：正規表示式 (regular expression)

   例如：Network News Transfer Protocol、Portable Network Graphics
   （可攜式網路圖形）

#. 務必保留 reStructuredText 格式（如：超連結名稱）

#. po 檔單行不應超過 79 字元寬度（Poedit 會處理，但也可以使用 `powrap
   <https://github.com/python/python-docs-zh-tw/wiki/%E5%90%84%E7%A8%AE-CLI-%E5%B0%8F%E5%B7%A5%E5%85%B7#powrap>`_
   來確保格式）

#. 高頻詞保留原文。因為翻譯後不一定能較好理解市面上 Python 的文章。 這些高頻詞\
   在 Glossary 中的譯文仍保持原文，並加註市面上的翻譯。

   例如：``int``、``float``、``str``、``bytes``、``list``、``tuple``、
   ``dict``、``set``、``iterator``、``generator``、``iterable``、
   ``pickle``


括號的使用
----------

如果括號中的文字包含中文，使用全形括號；如果括號中只有英文，使用半形括號並\
比照英文的形式加入前後文的空白。

例如：

- list（串列）是 Python 中很常見的資料型別。
- 在本情況使用 ``zip(*[iter(x)]*n)`` 是很常見的情況（Python 慣例）。
- 在超文件標示語言 (HTML) 中應注意跳脫符號。

reST 語法注意事項
---------------------

- ``:xxx:`...``` 即為 reST 的語法，應該在譯文中保留。

  例如：

  .. code-block:: rst

    Avoids tests using :func:`type` or :func:`isinstance`.

  翻譯為

  .. code-block:: rst

    避免使用 :func:`type` 或 :func:`isinstance` 進行測試。

- reST 諸多語法需要保留前後的空白。在中文裡，該空白可以用 :literal:`\\\\\  \ ` \
  來取代，製造一個沒有寬度的分隔符號。

  例如當 ``:ref:`detail-instruction`` 部分會被編譯為中文時：

  .. code-block:: rst

    For more information, please see :ref:`detail-instruction`.

  翻譯為

  .. code-block:: rst

    更多資訊請參考\\ :ref:`detail-instruction`。

- 超連結語法該要在譯文中保留原字串。

  例如：

  .. code-block:: rst

    `Documentation bugs`_ on the Python issue tracker

  應翻譯為

  .. code-block:: rst

    Python issue tracker 上\\ `文件的錯誤 <Documentation bugs_>`_

  才能正確顯示為「Python issue tracker 上\ `文件的錯誤 <#>`_」，並帶有正確連結且與\
  前文才不會有多餘的空白。

- 舉例中有程式碼時，前一段經常為 ``::`` 結尾，此記號\ `具有特殊意義
  <https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html#literal-blocks>`_，\
  除了該段落結尾為冒號外，也代表下段縮排為程式碼。翻譯時應改為 ``： ::``\
  （參考 `#568 <https://github.com/python/python-docs-zh-tw/discussions/568>`_）。

  例如：

  .. code-block:: rst

    Here is a code example::

      import sys
      print(sys.version)

  程式碼並不會出現在 po 檔之中，故在 po 檔中會顯示為

  .. code-block:: rst

    Here is a code example::

  此時翻譯應為：

  .. code-block:: rst

    以下是個程式範例： ::

使用 Skills 協助翻譯
====================

本專案在 ``.claude/skills/`` 目錄底下提供五個 Skill，協助你依照\ `翻譯守則`_\ 與\
`術語表 Glossary`_\ 進行翻譯與校對。

除了 `Claude Code <https://docs.anthropic.com/en/docs/claude-code>`_\ ，只要你使用
的 coding agent 支援 Skills（``SKILL.md``\ ）格式，並設定好對應的載入路徑，就能
共用同一套 Skill。本專案目前已內建以下 coding agent 的設定：

- **Claude Code**\ ：Skill 位於 ``.claude/skills/``\ ，在專案根目錄啟動時會自動\
  載入。
- **Codex**\ ：透過 ``.codex/AGENTS.md`` 以及 ``.codex/skills``\ （指向
  ``.claude/skills/`` 的符號連結）載入相同的 Skill。

其他 coding agent 只要建立指向 ``.claude/skills/`` 的對應設定，即可比照使用。

可用的 Skill 如下：

- ``translate-po``\ ：將 po 檔中尚未翻譯的條目由英文翻譯為臺灣繁體中文，並\
  遵循本專案的翻譯慣例。
- ``check-terminology``\ ：檢查用詞是否與術語表一致，並找出需要轉換為臺灣繁體\
  中文的用語。
- ``validate-translation``\ ：審閱已翻譯的條目，檢查用詞、標點、reST 語法與行\
  寬等問題。
- ``review-rendered-diff``\ ：將 po 檔的翻譯修改 render 成實際的文件頁面，在頁\
  面上標示修改前後的差異並截圖，方便在 Pull Request 中檢視。
- ``review-rendered-html``\ ：建置翻譯後的頁面，檢查實際顯示的內文是否通順、中英\
  文間距與排版是否正確，適合在送出 Pull Request 前自行校對。

事前準備
--------

- 安裝並設定好你偏好的 coding agent（例如 `Claude Code
  <https://docs.anthropic.com/en/docs/claude-code>`_ 或 Codex）。
- 將本專案 clone 到本機，並切換到對應的版本 branch（例如 ``3.15``\ ）。
- 在專案根目錄底下啟動 coding agent，Skill 才會被正確載入。

使用方式與範例
--------------

在 coding agent 的對話中，以自然語言請它使用對應的 Skill 並指定要處理的 po
檔即可。以下以 Claude Code 為例，示範如何翻譯 ``tutorial/introduction.po``\ ，並\
校對翻譯結果（其他 coding agent 的操作方式類似）。

**第一步：翻譯**

對 coding agent 輸入類似以下的指示：

.. code-block:: text

  請使用 translate-po skill 翻譯 tutorial/introduction.po 中尚未翻譯的條目

Skill 會找出 ``msgstr`` 為空或標記為 fuzzy 的條目，並依照翻譯守則填入譯文。
例如翻譯前：

.. code-block:: po

  #: ../../tutorial/introduction.rst:5
  msgid "An Informal Introduction to Python"
  msgstr ""

翻譯後（中英文之間會加入空白，專有名詞 ``Python`` 維持英文）：

.. code-block:: po

  #: ../../tutorial/introduction.rst:5
  msgid "An Informal Introduction to Python"
  msgstr "一個非正式的 Python 簡介"

**第二步：校對**

接著請 coding agent 使用 ``validate-translation`` 校對剛才的譯文：

.. code-block:: text

  請使用 validate-translation skill 檢查 tutorial/introduction.po

Skill 會將發現的問題分類為 ERROR、WARNING、INFO 並逐項列出，例如建議執行
``make lint`` 確認格式。你也可以使用 ``check-terminology`` 單獨檢查某個用詞，\
或整份 po 檔的術語一致性。

**第三步：檢視 render 結果**

若想確認修改在文件頁面上的實際樣子，可以請 coding agent 使用
``review-rendered-diff``\ ：

.. code-block:: text

  請使用 review-rendered-diff skill 檢視 tutorial/introduction.po 相對於 3.15 的修改

Skill 會分別 build 修改前後的頁面，並為每個有修改的段落截圖：小幅修改以紅色刪除\
線、綠色底色標示在段落中；整段新翻譯或大幅改寫則以上下兩個區塊對照。截圖預設\
存放在 ``.render-review/`` 目錄。使用前需先執行過 ``make prepare_deps``\ （或任\
一次 ``make build``\ ），準備好 ``../cpython`` 與 Sphinx 環境。

.. note::

  Skill 產生的譯文僅供輔助，送出 Pull Request 前請務必人工確認每一條翻譯是否\
  正確、是否符合\ `翻譯守則`_\ 。

翻譯記憶 (Translation Memory)
------------------------------

``translate-po``\ 、\ ``check-terminology`` 與 ``validate-translation`` 會在翻譯\
或校對時，從本專案既有的 po 檔中查詢相似的已翻譯條目與用詞的翻譯方式作為參考。\
此功能使用 `agentic-retrieval <https://github.com/josix/agentic-retrieval>`_
建立索引；未安裝時 Skill 會自動略過此步驟。查詢結果僅供參考，用詞仍以\
`術語表 Glossary`_\ 為準。

事前準備（目前僅支援 macOS 與 Linux）：

- 安裝 `uv <https://docs.astral.sh/uv/>`_\ 。
- 取得 agentic-retrieval 的原始碼，並將環境變數指向其中的 ``engine`` 目錄：

  .. code-block:: sh

    export AGENTIC_RETRIEVAL_ENGINE=/path/to/agentic-retrieval/engine

- agentic-retrieval 正式發布後，也可以改用 ``uv tool install`` 安裝，讓\
  ``retrieval`` 指令出現在 ``PATH`` 中，就不需要設定環境變數：

  .. code-block:: sh

    uv tool install "agentic-retrieval @ git+https://github.com/josix/agentic-retrieval.git#subdirectory=engine"

使用方式：

.. code-block:: sh

  .scripts/translation_memory.sh index                    # 建立或更新索引
  .scripts/translation_memory.sh query "cache decorator"  # 以英文查詢
  .scripts/translation_memory.sh query "快取 裝飾器"      # 以中文查詢

索引存放在專案根目錄的 ``.agentic-retrieval/``\ （已列入 ``.gitignore``\ ）。專案\
檔案更新後（例如 ``git pull``\ ），下一次查詢會自動重建索引。預設只列出已翻譯且\
未標記 fuzzy 的條目，可加上 ``--include-fuzzy`` 或 ``--include-untranslated``
調整。

術語表 Glossary
===============

為了讓翻譯保持統一，我們整理了一份\
`術語列表 <https://github.com/python/python-docs-zh-tw/wiki/%E8%A1%93%E8%AA%9E%E5%88%97%E8%A1%A8>`_\
如果翻譯過程中你覺得需要術語列表有所缺漏，請至 `Discussion \
<https://github.com/python/python-docs-zh-tw/discussions>`_ 開啟新的討論補充術語。\
新增的術語，將會於每次 Sprint 中共同討論是否合併進術語列表。



問題回報與討論
==============

如果有需要共同討論的問題，請開設一個新的 Issue_。如果是翻譯上遇到困難需要\
幫助，則可以使用 Discord_。

.. _Issue: https://github.com/python/python-docs-zh-tw/issues
.. _Discord: https://discord.gg/44XheGXhWH

另外，此翻譯的 coordinator 為 `mattwang44 <https://github.com/mattwang44>`_ 和 \
`josix <https://github.com/josix>`_，你也可以分別透過以下 email 聯繫：\
``mattwang44 at gmail dot com``, ``josixwang at gmail dot com``。


額外翻譯資源
============

- Discord channel `discord.gg/44XheGXhWH`_
- `Doc-SIG mailing list <https://mail.python.org/mailman/listinfo/doc-sig>`_
- `PEP 545 <https://www.python.org/dev/peps/pep-0545/>`_
- `zh_CN Translation of the Python Documentation
  <https://github.com/python/python-docs-zh-cn>`_
- `Cambridge Dictionary <https://dictionary.cambridge.org/>`_


維護、預覽
==========

以下的指令皆預設在本機端 ``python-docs-zh-tw`` clone 的根目錄執行，同時預設\
在同一個目錄底下有一個 CPython clone，如下：

::

  ~/
  ├── python-docs-zh-tw/
  └── cpython/

若要在本機端 clone 一個 CPython，可以使用以下指令：

.. code-block:: bash

  $ git clone --depth 1 --no-single-branch https://github.com/python/cpython.git

這樣可以避免下載完整的 commit 歷史（對輸出文件沒什麼幫助），但仍然能把所有的
branch clone 下來。

與 CPython 同步最新的 pot 檔 (目前由 GitHub Actions 定時代為執行)
----------------------------------------------------------

pot 檔為翻譯的樣板檔案，它包含需要翻譯的原始字串 (*msgid*) 跟其對應的空白翻譯字串 (*msgstr*)，\
此步驟會參考最新的 CPython 中的 pot 檔來更新 po 檔。如果是之前在 po 檔中已填入過翻譯字串但參考的 \
pot 檔的 ``msgid`` 已有變動，則此指令會自動加上 ``#, fuzzy`` 的標記，代表內容有些許差異需要更新。

.. code-block:: bash

  $ make merge

尋找有翻譯過但需校閱的 fuzzy entries
---------------------------------

在 po 檔中，你會看到 ``#, fuzzy`` 的字樣，這就表示了接下來的字串是 fuzzy entry，需要更新翻譯。\
你可以自行用習慣的文字編輯器、Linux 指令搜尋有包含此字樣的檔案，但請記得 ``#, fuzzy`` 標記的翻譯字串\
有可能是尚未翻譯過的空白字串 (*msgstr*)。執行下列指令會列出有 *Fuzzy entries* 的檔案且會排除這個情形。

.. code-block:: bash

  $ make fuzzy

Project History
===============

This translation project was created by Liang-Bo Wang in late-2015, the
translations were hosted on https://docs.python.org.tw/3, and the project
includes daily auto-build sever, documentation website enhancement for
translations and project management on the `python-doc-tw
<https://github.com/python-doc-tw>`_ GitHub organisation. The translations
were done on Transifex, with `our own translation team and project
<https://www.transifex.com/python-tw-doc>`_. People who've contributed
on this Transifex project are listed in `TRANSLATORS`_

.. _TRANSLATORS: TRANSLATORS

In mid-2018, thanks to `PEP 545 <https://www.python.org/dev/peps/pep-0545/>`_
and the Doc-SIG community, this project has migrated to Python's Github
organisation and will become the official Taiwanese Mandarin translation of the
documentation.


Acknowledgement
===============

This translation project is highly influenced by python-doc-ja_ and
python-doc-fr_'s translation architecture and workflow (i.e. a shameless
copy). We truly appreciate their contributions.

.. _python-doc-ja: https://github.com/python-doc-ja/python-doc-ja
.. _python-doc-fr: https://github.com/python/python-docs-fr

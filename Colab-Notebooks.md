SRG-Colabs

2023-07-01-Saturday: 11:17:21

Pokemon Strategy
https://colab.research.google.com/drive/116ajE15CF9lqba1AXS_ckHIhZXdk_5UH?usp=sharing#scrollTo=91581e60-6051-40ae-bba6-8fa08ffbb728
UCB-Building.ipynb. first to work, built with Chat; uses gdown
https://colab.research.google.com/drive/1j7vtnYtjlfGzf9uGEBC6miGl-mFsEr19#scrollTo=66HbQdk0sGAT
29Je_Repair_byhand_entry.ipynb
https://colab.research.google.com/drive/10gNpvHvvnrk8AF27eSoc6zgDYenyUShI#scrollTo=ZYp-PbNHBE6i
uses three lines:
code
import pandas as pd

Define the Google Drive file ID from the shared link
file_id = '14rNhHoEGMhANVVEiGzwZWz5qZa_qlRiQLAWFZzAKOmg'

Construct the URL for the Google Drive file
url = f'[https://docs.google.com/spreadsheets/d/{file_id}/export?format=xlsx](https://docs.google.com/spreadsheets/d/%7Bfile_id%7D/export?format=xlsx)'

Read the .xlsx file into a pandas DataFrame with the first row as column headers
repair_byhand = pd.read_excel(url, header=1)

- Find_xlsx.ipynb: https://colab.research.google.com/drive/1ax0eBQMexbrR4LIG2pEO5teSWxE2Frqv#scrollTo=oRLrUjpM6g5_
- Get_xlsx_in_folder.ipynb: https://colab.research.google.com/drive/1NozA462c7oSyajDxRFG5Zsbe_PzGWizu#scrollTo=UiUtcvVxGaje
- pdf2txt.ipynb: https://colab.research.google.com/drive/1M4CbN8PCQiK5TjLVXAAC0xl8EAclJt7z?usp=sharing#scrollTo=eOv_IUfPswW4
- 29Je_Repair_byhand_entry.ipynb: https://colab.research.google.com/drive/10gNpvHvvnrk8AF27eSoc6zgDYenyUShI#scrollTo=XQXt-OC6Vjax
- build_new_JN.ipynb: https://colab.research.google.com/drive/1h1MxSAoQlglZo-EF5aD7mus8UgqVYcfT#scrollTo=xVY8_XT0EkV-
-
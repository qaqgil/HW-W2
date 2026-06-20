import time
import random
import numpy as np
from collections import deque

# ==========================================
# 第一部分：模擬大資料客戶的運算 (Static Array vs List)
# ==========================================
print("--- 第一部分：大資料運算測試 ---")
DATA_SIZE = 5_000_000 # 模擬 500 萬筆資料

# 建立資料的測試
start_time = time.time()
# TODO 1-1: 使用 Python 原生 List 建立大資料
py_list = list(range(DATA_SIZE))
print(f"List 建立時間:\t\t {time.time() - start_time:.5f} 秒")

start_time = time.time()
# TODO 1-2: 使用 Numpy Array 建立大資料
np_array = np.arange(DATA_SIZE)
print(f"Numpy Array 建立時間:\t {time.time() - start_time:.5f} 秒")

# 大量資料運算的測試 (例如每個數字 + 1)
start_time = time.time()
# TODO 2-1: Python List 大資料運算 (使用 List Comprehension)
py_list_result = [x + 1 for x in py_list]
print(f"List 運算(+1)時間:\t {time.time() - start_time:.5f} 秒")

start_time = time.time()
# TODO 2-2: Numpy Array 大資料運算 (向量化運算)
np_array_result = np_array + 1
print(f"Numpy Array 運算(+1)時間: {time.time() - start_time:.5f} 秒")

'''
TODO 3-1、3-2、3-3 解答區
3-1. 哪一種資料結構在「大量數值運算」上比較快？
答：Numpy Array 快非常多。

3-2. 承上題，為什麼會有這樣的時間差異？
答：因為 Numpy Array 底層是用 C 語言實作的連續記憶體空間 (Static Array)，並且支援「向量化 (Vectorization)」運算，可以直接對整批資料進行底層運算，免去 Python 迴圈的成本。

3-3. Python 原生的 List 在記憶體儲存上有何不同？
答：Python List 是一個存放「物件參考(指標)」的陣列，而不是直接存放數值本身。因此在運算時需要不斷尋址，且記憶體空間不一定連續，導致處理大量數值時效能較差。
'''

print("\n" + "="*40 + "\n")

# ==========================================
# 第二部分：30萬人的演唱會排隊系統 (Deque vs List)
# ==========================================
print("--- 第二部分：演唱會排隊系統測試 ---")
PEOPLE_COUNT = 300_000

# 初始化排隊隊伍
queue_list = list(range(PEOPLE_COUNT))
queue_deque = deque(range(PEOPLE_COUNT))

# 情境一：「VIP 頭部插隊」 (在 index 0 插入元素)
VIP_COUNT = 5_000 # 5000個 VIP 插隊

start_time = time.time()
# TODO 4-1: 使用 Python List 模擬 VIP 頭部插隊
for i in range(VIP_COUNT):
    queue_list.insert(0, -i) # 在最前方插入
print(f"List 頭部插隊時間:\t {time.time() - start_time:.5f} 秒")

start_time = time.time()
# TODO 4-2: 使用 Deque 模擬 VIP 頭部插隊
for i in range(VIP_COUNT):
    queue_deque.appendleft(-i) # 在最前方插入
print(f"Deque 頭部插隊時間:\t {time.time() - start_time:.5f} 秒")


# 情境二：「隨機抽查」 (透過 Index 隨機存取中間的元素)
CHECK_COUNT = 5_000
# 預先產生 5000 個隨機位置
random_indices = [random.randint(0, PEOPLE_COUNT - 1) for _ in range(CHECK_COUNT)]

start_time = time.time()
# TODO 5-1: 使用 Python List 模擬隨機抽查
for idx in random_indices:
    _ = queue_list[idx]
print(f"List 隨機抽查時間:\t {time.time() - start_time:.5f} 秒")

start_time = time.time()
# TODO 5-2: 使用 Deque 模擬隨機抽查
for idx in random_indices:
    _ = queue_deque[idx]
print(f"Deque 隨機抽查時間:\t {time.time() - start_time:.5f} 秒")

'''
TODO 6-1、6-2 解答區
6-1. 在「VIP 頭部插隊」情境下，Deque 與 List 誰的表現更好？為什麼？
答：Deque 表現極佳。因為 Deque 底層是雙向鏈結串列 (Doubly Linked List)，在頭尾新增/刪除元素的時間複雜度為 O(1)。而 List 若要在頭部插入元素，必須將後方所有元素往後挪動一個位置，時間複雜度為 O(N)。

6-2. 在「隨機抽查」情境下，Deque 與 List 誰的表現更好？為什麼？
答：List 表現較好。因為 List 本質上是動態陣列，支援「隨機存取 (Random Access)」，透過索引抓取資料的時間複雜度為 O(1)。而 Deque 要尋找特定索引的資料時，必須從頭（或尾）一步步走訪過去，時間複雜度為 O(N)。
'''

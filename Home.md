# https://www.youtube.com/watch?v=Nkw6Jg_Gi4w&list=PLj8W7XIvO93rJHSYzkk7CgfiLQRUEC2Sq
class insertSort:
    def __init__(self, list):
        self.list = list

    def showList(self):
        print(list)

    def insertion_sort3(self):
        for i in range(1, len(self.list)):
            curNum = self.list[i]
            k = 0
            for j in range(i - 1, -2, -1):
                k = j
                if self.list[j] > curNum:
                    self.list[j + 1] = A[j]
                else:
                    break
            self.list[k + 1] = curNum


list = [1, 0, 3, 4]
sortTool = insertSort(list)
sortTool.showList()
sortTool.insertion_sort3()
sortTool.showList()

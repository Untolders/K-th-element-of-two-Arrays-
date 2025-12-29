Given two sorted arrays a[] and b[] and an element k, the task is to find the element that would be at the kth position of the combined sorted array.

Examples :
```
Input: a[] = [2, 3, 6, 7, 9], b[] = [1, 4, 8, 10], k = 5
Output: 6
Explanation: The final combined sorted array would be [1, 2, 3, 4, 6, 7, 8, 9, 10]. The 5th element of this array is 6.```
```
```
Input: a[] = [1, 4, 8, 10, 12], b[] = [5, 7, 11, 15, 17], k = 6
Output: 10
Explanation: Combined sorted array is [1, 4, 5, 7, 8, 10, 11, 12, 15, 17]. The 6th element of this array is 10.
```
Constraints:
1 ≤ a.size(), b.size() ≤ 106
1 ≤ k ≤ a.size() + b.size()
0 ≤ a[i], b[i] ≤ 108
```cpp
class Solution {
  public:
    int kthElement(vector<int> &a, vector<int> &b, int k) {
       vector<int>temp(k);
        int index=0;
        int i=0,j=0;
        
        while(i<a.size() && j<b.size() && index<k){
              if(a[i]<b[j]){
                  temp[index++]=a[i];
                  i++;
              }
              else{
                  temp[index++]=b[j];
                  j++;
              }
        }
        while(i<a.size() && index<k){
            temp[index++]=a[i++];
        }
        while(j<b.size() && index<k){
            temp[index++]=b[j++];
        }
        return temp[k-1];
    }
};
```

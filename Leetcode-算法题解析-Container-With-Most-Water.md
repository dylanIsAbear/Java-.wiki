## 题目
Given n non-negative integers a1, a2, ..., an , where each represents a point at coordinate (i, ai). n vertical lines are drawn such that the two endpoints of line i is at (i, ai) and (i, 0). Find two lines, which together with x-axis forms a container, such that the container contains the most water.

Note: You may not slant the container and n is at least 2.

## 解析
就是根据木桶原理找到最大的矩形面积。

## 我的方法：
    public int maxArea(int[] height) {
        int largest = 0;

        for(int i = 0; i < height.length; i++){
            for(int j = i+1;j < height.length; j++){
                largest = Math.max(largest,height[i]>height[j]?height[j]*(j-i):height[i]*(j-i));
            } 
        }
        
        return largest;
    }
时间复杂度:O(n^2)

## 分析
就是简单的暴力for循环嵌套，找到最大的矩形就记录下来。

## 答案方法
    public int maxArea(int[] height) {
        int maxarea = 0, l = 0, r = height.length - 1;
        while (l < r) {
            maxarea = Math.max(maxarea, Math.min(height[l], height[r]) * (r - l));
            if (height[l] < height[r])
                l++;
            else
                r--;
        }
        return maxarea;
    }

## 解析

通过挪动两个指针来匹配一个最大的矩阵，一次循环可以挪动两根指针，所以复杂度是O(n)，很巧妙的方法！



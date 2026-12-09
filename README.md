<div align="center">
  <img src="./pslib-logo.webp" width="86" height="45">
  <h3 align="center">A project comparing the efficiency of sorting algorithms</h3>

  Bohuslav Čermák, Vít Dobrovský
  
  <p align="center">
    <br />
    <a href="https://github.com/pslib-cz/2024-p2a-prg-sortingcomparsion-cermakdobrochlap/blob/main/%C4%8Cerm%C3%A1k-Dobrovsk%C3%BD_Ro%C4%8Dn%C3%ADkov%C3%BD%20projekt%20-%20porovn%C3%A1n%C3%AD%20%C5%99ad%C3%ADc%C3%ADch%20algoritm%C5%AF.docx"><strong>Project document</strong></a>
    |
    <a href="https://pslib.sharepoint.com/sites/studium/prg/SitePages/CSharp-Project-SortingEffectivity.aspx">Project assignment</a>
  </p>
</div>

<br />

## About the project
This work focuses on analyzing and comparing two sorting algorithms - Bubble Sort and Quick Sort. The goal is to evaluate their efficiency with respect to the size and type of data sets, with an emphasis on time complexity and memory usage.

It builds on the theoretical principles of sorting: Bubble Sort is simple but inefficient for larger data sets, while Quick Sort is more efficient thanks to its divide-the-data approach.

The work presents test results on various data sets that show the performance differences between the two algorithms. These results help choose the right algorithm for specific needs.

<br />

## Sorting algorithms used
### Bubble Sort
Bubble Sort walks through the list and compares adjacent elements. If they are in the wrong order, they are swapped. The process repeats until the list is sorted.

#### Characteristics - theoretical
Parameter      | Description
------------- | -------------
Time complexity  | O(n²) (average and worst case), O(n) (best case)
Memory usage  | O(1) - constant amount of memory
Stability  | Yes - preserves the order of equal values
Speed  | Slow for large data sets
Implementation simplicity  | Very simple
Use case | Suitable for small data sets

<br />

### Quick Sort
Quick Sort works on the "divide and conquer" principle. First a pivot is chosen, an element that splits the list into two parts. One part contains elements smaller than the pivot, the other larger ones. The process repeats recursively for each part until all parts are sorted.

#### Characteristics - theoretical
Parameter      | Description
------------- | -------------
Time complexity  | O(n log n) (average and best case), O(n²) (worst case)
Memory usage  | O(log n) - requires a stack for recursion
Stability  | No - does not preserve the order of equal values
Speed  | Fast, even for large data sets
Implementation simplicity  | Relatively more complex than Bubble Sort
Use case | Suitable for large data sets

<br />

## Choice of data sets
We tested the sorting algorithms on data sets of different sizes and compared their performance. We chose these data sets:

| Type                | Number of items  |
|--------------------|------------|
| Random tiny     | 10         |
| Sorted tiny    | 10         |
| Random small       | 100        |
| Sorted small      | 100        |
| Random medium    | 1000       |
| Sorted medium   | 1000       |
| Random large      | 10000      |
| Sorted large     | 10000      |
| Random very large| 100000    |
| Sorted very large| 100000   |
| Random gigantic | 1000000   |
| Sorted gigantic| 1000000   |

# Linear Search in Java

## 📌 Overview
This project demonstrates the **Linear Search** algorithm in Java. Linear Search is one of the simplest searching techniques where each element of an array is checked sequentially until the target element is found or the array ends.

---

## 🚀 Features
- Searches for a given element in an array.
- Returns the index of the element if found.
- Displays **"not found"** if the element does not exist.
- Beginner-friendly Java implementation.

---

## 🛠️ Technologies Used
- Java
- VS Code / Eclipse / IntelliJ IDEA
- JDK 8 or above

---

## 📂 Project Structure

```
LinearSearch/
│── linearsearch.java
│── README.md
```

---

## 💻 Code Explanation

### Method: `linear(int number[], int key)`

- Takes an integer array and the key to search.
- Traverses the array from the first element to the last.
- If the key matches an element, its index is returned.
- If the key is not found, returns `-1`.

---

## ▶️ Sample Input

```java
int number[] = {2, 4, 6, 8, 10, 14, 16};
int key = 10;
```

---

## ✅ Sample Output

```
key is at index:4
```

If the key is not present:

```
not found
```

---

## ⏱️ Time Complexity

| Case | Complexity |
|------|------------|
| Best Case | O(1) |
| Average Case | O(n) |
| Worst Case | O(n) |

---

## 💾 Space Complexity

```
O(1)
```

---

## 📖 How It Works

1. Start from the first element of the array.
2. Compare each element with the key.
3. If the key is found, return its index.
4. If the loop ends without finding the key, return `-1`.

---

## ▶️ How to Run

### Compile

```bash
javac linearsearch.java
```

### Execute

```bash
java linearsearch
```

---

## 📌 Example

**Array**

```
[2, 4, 6, 8, 10, 14, 16]
```

**Key**

```
10
```

**Result**

```
key is at index:4
```

---

## 🎯 Learning Outcomes

- Understand the Linear Search algorithm.
- Learn how arrays are traversed in Java.
- Understand searching techniques and their time complexity.
- Practice writing methods and using loops.

---

## 👩‍💻 Author

**Neha Yadav**

B.Tech – Computer Science Engineering  
Sister Nivedita University

---
⭐ If you found this project helpful, consider giving it a star on GitHub!

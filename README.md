# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
## (i) To find the L and U matrix
Step 1:
Start.

Step 2:
Input the matrix 𝐴,A from the user.

Step 3:
Store the matrix as a NumPy array.

Step 4:
Call the LU decomposition function from scipy.linalg.lu(A) which decomposes the matrix into three matrices: P: Permutation matrix L: Lower triangular matrix U: Upper triangular matrix

Step 5:
Extract P, L, and U from the function output.

Step 6:
Display the L (lower triangular matrix). Display the U (upper triangular matrix).

Step 7:
End.

## (ii) To find the LU Decomposition of a matrix
Step 1:
Start

Step 2:
Input the coefficient matrix A.

Step 3:
Input the constant matrix (right-hand side vector) B.

Step 4:
Perform LU factorization of matrix A using lu_factor(A), which returns: A combined matrix containing the factors of L and U. A pivoting array P representing row interchanges.

Step 5:
Solve the system of equations AX=B using the LU factors and the pivoting array with lu_solve((L, P), B).

Step 6:
Store the result in variable X.

Step 7:
Print the solution vector X.

Step 8:
End

## Program:
(i) To find the L and U matrix
```
/*
Program to find the L and U matrix.
Developed by: R.TEJASWINI
RegisterNumber: 212224230218
*/
```
```
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu
A=np.array(eval(input()))
P,L,U=lu(A)
print(L)
print(U)
```
(ii) To find the LU Decomposition of a matrix
```
/*
Program to find the LU Decomposition of a matrix.
Developed by: R.TEJASWINI
RegisterNumber: 212224230218
*/
```
```
# To print X matrix (solution to the equations)
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu_factor, lu_solve
A=np.array(eval(input()))
B=np.array(eval(input()))
lu,piv=lu_factor(A)
X=lu_solve((lu,piv),B)
print(X)
```
## Output:

<img width="1070" height="973" alt="image" src="https://github.com/user-attachments/assets/9f6cefd1-6de6-4cd7-8300-610e857117d4" />

<img width="862" height="950" alt="image" src="https://github.com/user-attachments/assets/bce4d79d-88aa-4d26-96c8-f66c16a08834" />


## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.


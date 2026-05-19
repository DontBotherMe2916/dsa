def sapxep(A):
    for i in range(len(A)):
        j = i
        while j > 0 and A[j] < A[j-1]:
            A[j], A[j-1] = A[j-1], A[j]
            j = j - 1

def kt_hoanvi(A):
    sapxep(A)

    for i in range(len(A)):
        if A[i] != i + 1:
            return False

    return True

A = [2,1,4,3]

if kt_hoanvi(A):
    print("CO")
else:
    print("KHONG")

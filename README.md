def print_num(n):
    if n<0:
        return
    print(n)
    print_num(n-1)

n=int(input("Enter number: "))
print_num(n)
Output
Enter number: 5
5
4
3
2
1
0


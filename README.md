import sys

def solve():
    # Read the single input integer from standart input
    line  = sys.stdin.readline().strip()
    if not line:
        return
    n = int(line)
    sequence = []

    # Generate the Collatz sequence 
    while n != 1:
        sequence.append(str(n))
        if n % 2 == 0:
            n = n // 2
        else:
            n = 3 * n + 1

    # Append the final 1 to the sequence
    sequence.append('1')

    # Print the full sequence space-seperated
    print("".join(sequence))

if __name__ == "__main__":
    solve()      



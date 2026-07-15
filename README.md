def find_duplicates(items):
    duplicates = []

    for item in items:
        if items.count(item) > 1 and item not in duplicates:
            duplicates.append(item)

    return duplicates


if __name__ == "__main__":
    values = [1, 2, 3, 2, 4, 5, 3, 6]

    print(f"Values: {values}")
    print(f"Duplicates: {find_duplicates(values)}")

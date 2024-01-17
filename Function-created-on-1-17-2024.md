Today, we made this nice function:

'''python
def lucky7(test_value):
  """ Check if the input is between 1 and 10, and ==7 """
  if test_value > 10:
    print("This value is greater than 10")
    return 99
  if test_value < 1:
    print("This value is less than 1")
    return -99
  if test_value == 7:
    print("Lucky guess")
    return 1
  else:
    print("Better luck next time")
    return 0
'''
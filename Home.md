
`from functools import reduce

DIGITS = {'0':0,'1':1, '2':2,'3':3,'4':4,'5':5,'6':6,'7':7,'8':8,'9':9 }

def str2float(s):

	def char2num(s):
		return DIGITS[s]

	def char2float(s):
		x = list(s).index('.')
		print("hello")
		print(x)
		return reduce(lambda x,y:10*x+y,map(char2num,s[:x]))+reduce(lambda x,y:0.1*x+0.01*y,map(char2num,s[x+1:]))

print('str2float(\'123.456\') =', str2float('123.456'))`

처음 python lambda를 접했을 때는 이건 뭥미??
왜 사용하는 거지??
라는 의문을 갖고 여러 웹사이트를 돌아다녔으나...
결론은 내지 못하였다.
But 실제로 codewar에서 문제를 접하고 나니 아하! 이래서 사용하는구나! 느끼게 되었다.
책에서는 - 한줄의 간단한 함수가 필요한 경우나 프로그램의 가독성을 위해 혹은 함수를 인자로 넘겨줄 때 사용
코드를 보면 이해가 더 잘되는데

http://www.codewars.com/kata/54784a99b5339e1eaf000807
`
    def get_function(sequence):  
        m = sequence[0]
        n = sequence[1]-m
        for i in xrange(2, len(sequence)):
            new = (sequence[i]-m)/i
            if (new != n):
                return   'Non-linear sequence'
    return lambda x: x*n+m
`
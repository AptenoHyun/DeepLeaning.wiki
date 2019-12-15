Shared_ptr을 쓰려고 형변환을 하던 중 자꾸 메모리 주소가 바꿔어 버렸다.
처음엔 이해가 안가서 확인해보다보니.. Type Cast를 쓴 게 문제 였다.

`(((CMatrix<Ty>) * m_T)[i][j]) `
이런식으로 바꿔 쓰니 

`CMatrix<Ty>& tempMatrix = *m_T;`

`std::cout << "ptr1 : "<<&(((CMatrix<Ty>) * m_T)[i][j]) << " : " << &tempMatrix[i][j] << std::endl;`

`ptr1 : 007A3F88 : 007A3908`
메모리 주소가 달라졌다.

가만 생각해보니 TypeCast는 새로운 형을 받기 위한 값을 만들고, 그 값에 데이터를 변환해서 넣는다는 생각이 났다.

`copy Constructor`
역시 Copy Constructor가 호출된다.
즉, 새로운 Class를 할당하고, 그 Class의 복사 생성자를 호출했기 때문에 계속 다른 메모리가 호출되던 것.
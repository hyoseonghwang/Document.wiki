### remote FTP File이 존재하는지 확인하는 문
FTPFile remoteFile = ftpClient.mlistFile(remoteFilePath);
			if (remoteFile == null)
			{
				msg = remoteFilePath  + "디렉토리가 존재하지 않습니다.";
				throw new Exception(msg);
			}
			


### 스프링에서 auto_increment  컬럼  insert 값 반환

*.xml

1. keyProperty="id"에서 id는 auto_increment  컬럼인데 Map.get("id")에서 사용한다.

<insert id="insert1"
		parameterType="Map" useGeneratedKeys="true" keyProperty="id" >

		insert into table
		( col1, col2)
		values
		( #{col1},#{col2})
</insert>

2.  소스 부분 
public int insertUser() throws Exception {
    HashMap<String, Object> inputMap = new HashMap<String, Object>();
    inputMap.put("name", "이름");
    inputMap.put("phoneNo", "전화번호");
    sqldao.insert("createPet", inputMap);

    BigInteger newID = (BigInteger)inputMap.get("id");
    return newID.intValue();
}
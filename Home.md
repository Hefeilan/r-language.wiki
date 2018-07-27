Welcome to the r-language wiki!
matrix(1:20,nrow=4,ncol=5)
matrix(1:20,ncol=5,nrow=4)
matrix(c(1:20),nrow=4,ncol=5)
matrix(c(1:30),c(4,5))#这个就是错误的因为没有指定什么是行和列
matrix(c(1:20),nrow=4)
matrix(c(1:20),nrow=3)#会报错，因为整除不了

#完整形式matrix(一列向量，nrow=，ncol=，byrow=T/F(默认是按列，也就是F)，dimnames=list（横竖坐标的向量）)

#eg
y<-matrix(1:20,nrow=4)
y
cells<-c(1,26,24,68)
rnames<-c("R1","R2")
cnames<-c("c1","c2")

mymatrix<-matrix(cells,nrow=2,byrow =TRUE,dimnames=list(rnames,cnames))#矩阵里面居然有列表
mymatrix


#数组 array=(数据，维度，dimnames=xxx)
dim1<-c("a1","a2")
dim2<-c("b1","b2","b3")
dim3<-c("c1","c2","c3","c4")
z<-array(1:24,c(2,3,4),dimnames=list(dim1,dim2,dim3))
z

#数据框
data.frame(c(1,2,3),c(1,2,3,4,5))#这个就会报错，参数行就不同

#在一个数据中，要调用必须要用data.name$向量的名称
#所以用attach(数据集的名称)
#detac(数据集)移除
git remote add origin https://github.com/Hefeilan/r-language.git
git push -u origin master
#with（数据集名称{变量名称在里面操作，就不会有问题。}）


#因子
#在r中，有序的变量和名义型变量被称为因子
status<-c("b","c","f")
status<-factor(status,ordered = TRUE)
status
status<-c("p","i","e","p")
status<-factor(status,ordered = TRUE)
status
#神奇的事情是，factor是按首字母的顺序来进行排序的（level）,也就是我们所说的离散型变量


patientID<-c(1,2,3,4)
age<-c(25,34,28,52)
diabetes<-c("Type1","Type2","Type1","Type1")
status<-c("poor","improved","excellent","poor")
diabetes<-factor(diabetes)
status<-factor(status,ordered=TRUE)
patientdata<-data.frame(patientID,age,diabetes,status)
str(patientdata)#显示对象的结构
summary(patientdata)

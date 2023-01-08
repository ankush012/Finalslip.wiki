SLIP 15
Define a class SavingAccount (accNo, name, balance, minBalance).Define appropriate constructors and operations withdraw(), deposit(),viewBalance(). Create an array of Saving Account objects and perform operations and display them.
import scala.io.StdIn._
import scala.util._
class CurrentAccount(var ano:Int,var nam:String,var minBal:Float)
{
var accNo:Int=ano
var name:String=nam
var balance:Float=minBal
var minBalance:Float=minBal
def withdraw()
{
println("Enter the amount to be withdraw:")
var amt:Float=scala.io.StdIn.readFloat()
if((balance-amt)<=minBalance)
{
println("Balance withdraw successfully:")
balance=balance-amt
println("Remaining Balance="+balance)
}
else
{
println("you can only withdraw amount greater than minBalance i.e."+minBalance)
}
}
def deposit()
{
println("Balance before deposit is="+balance)
println("Enter the amount to deposit:")
var amt=scala.io.StdIn.readFloat()
balance=balance+amt
println("Balance after deposit="+balance)
}
def viewBalance()
{
println("Account Balance="+balance)
}
}
object CurrentAccountDemo
{
def main(args:Array[String]) =
{
println("Create New Account For Customer:")
println("Enter the account number:")
var ano=scala.io.StdIn.readInt()
println("Enter the account holder name:")
var nam=scala.io.StdIn.readLine()
println("Enter the account minimum balance:")
var min=scala.io.StdIn.readFloat()
var obj=new CurrentAccount(ano,nam,min)
var op=4
do
{
println("1.withdraw")
println("2.deposit")
println("3.viewBalance")
println("4.exit")
println("Enter the operation you want to perform:")
op=scala.io.StdIn.readInt()
op match
{
case 1 =>obj.withdraw()
case 2 =>obj.deposit()
case 3 =>obj.viewBalance()case whoa =>println("Unexpected case:"+whoa.toString)
}
}while(op!=4);
}
}
Olympic
> db.createCollection('Olympic')
> db.createCollection('Country')
Olympics
> db.Olympics.insert({"Name":"Tokyo Olympics",Year:2020,Games:["Shooting","Badminton","Swimming"]})
> db.Olympics.insert({"Name":"Nagano Olympics",Year:2015,Games:["Shooting","Badminton","Gymnastics","Swimming","Cricket","Boating"]})
> db.Olympics.insert({"Name":"Rio Olympics",Year:2010,Games:["Gymnastics","Badminton","Swimming"]})
> db.Olympics.insert({"Name":"Beijing Olympics",Year:2008,Games:["Shooting","Football","Swimming"]})
> db.Olympics.insert({"Name":"London Olympics",Year:2000,Games:["Cycling","Badminton","Swimming"]})
Countries
> db.Countries.insert({"Name":"USA",Olympics:"Nagano Olympics",Year:2015,Games:["Badminton"],Medal:"Silver"})
> db.Countries.insert({"Name":"India",Olympics:"Nagano Olympics",Year:2015,Games:["Badminton"],Medal:"Silver"})
> db.Countries.insert({"Name":"Japan",Olympics:"Nagano Olympics",Year:2015,Games:["Badminton"],Medal:"Silver"})
> db.Countries.insert({"Name":"Brazil",Olympics:"Nagano Olympics",Year:2015,Games:["Badminton","Gymnastics","Swimming","Cricket","Boating","Shooting"],Medal:"Gold"})
> db.Countries.insert({"Name":"India",Olympics:"London Olympics",Year:2000,Games:["Swimming"],Medal:"Bronze"})
> db.Countries.insert({"Name":"China",Olympics:"London Olympics",Year:2015,Games:["Swimming"],Medal:"Bronze"})
> db.Countries.insert({"Name":"South Korea",Olympics:"Rio Olympics",Year:2010,Games:["Shooting"],Medal:"Gold"})
OUERIES
1.
> db.Olympics.find({Year:2008},{Games:1}).pretty();
2.
> db.Countries.find({Year:2015},{Name:1}).sort({Name:1}).pretty();
3.
> db.Countries.find({$where:"this.Games.length>2",Year:2015},{Name:1}).pretty();
4.
> db.Countries.find({Medal:"Silver",Games:"Badminton",Year:2015},{Name:1}).pretty()
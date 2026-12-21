//A Student Management System developed using Java to manage student information efficiently. It allows users to add, view, search, and update //student records, making student data management simple and organized.
import java.util.*;
public class p1 {
    String[]name;
    int[]age;
    String[]course;
    String[]branch;
    int[]std_id;
     static void get_details(int roll,String[]name,int[]age,String[]course,String[]branch,int[]std_id){
        System.out.println(name[roll]);
         System.out.println(age[roll]);
         System.out.println(course[roll]);
         System.out.println(branch[roll]);
         System.out.println(std_id[roll]);
    }
    static void all_data(String[]name,int[]age,String[]course,String[]branch,int[]std_id){
        for(int  i = 0; i <name.length;i++)
        if(name[i]!=null){
         System.out.println("name"+" "+name[i]);
         System.out.println("age"+" "+age[i]);
         System.out.println("course"+" "+course[i]);
         System.out.println("branch"+" "+branch[i]);
         System.out.println("std_id"+" "+std_id[i]);
        }
        

    }
   static void update(int roll, String[] name, int[] age,String[] course, String[] branch, int[] std_id,Scanner sc) {
    System.out.println("if u want to update name press 1");
     System.out.println("if u want to update age press 2");
      System.out.println("if u want to update course press 3");
       System.out.println("if u want to update branch press 4");
        System.out.println("if u want to update std_id press 5");
        
        int choice = sc.nextInt();
        if(choice==1){
            System.out.println("enter the new name : ");
            name[roll] = sc.next();
        }
        else if(choice==2){
            System.out.println("enter the age : ");
            age[roll]=sc.nextInt();
        }
        else if(choice==3){
            System.out.println("enter the course : ");
            course[roll]=sc.next();
        }
        else if(choice==4){
            System.out.println("enter the branch : ");
            branch[roll]=sc.next();
        }
        else if(choice==5){
            System.out.println("enter the std_id : ");
            std_id[roll]=sc.nextInt();
        }
        else{
            System.out.println("invalid");
        }
       

}
        
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    String []name= new String[5];
    String []course= new String[5];
    String []branch= new String[5];
    int []std_id = new int[5];
    int[]age=new int[5];
    int count = 0;

    for(int i= 0; i<5; i++){
    System.out.println("enter name for roll no" +" "+i);
    name[i]=sc.next();
    System.out.println("enter age for roll no"+" "+i);
    age[i]=sc.nextInt();
     System.out.println("enter course for roll no"+" "+i);
    course[i]=sc.next();
     System.out.println("enter branch for roll no"+" "+i);
    branch[i]=sc.next();
     System.out.println("enter std_id for roll no"+" "+i);
    std_id[i]=sc.nextInt();
    System.out.println("Press 0 for exit and 1 for continue");
    int choice = sc.nextInt();
    count ++;
    

    if(choice==0){
    break;
    }
   
    }

   while(true){
    


    System.out.println("========= Student Management System ========");
    System.out.println("1. All Student Detail");
    System.out.println("2. Update Details");
    System.out.println("3. Get Specific Student Detail");
    System.out.println("4. Exit");

    System.out.println("Enter your choice:");
    int choice = sc.nextInt();

    if(choice == 1) {
        all_data(name, age, course, branch, std_id);
    }

    else if(choice == 2) {

        System.out.println("Enter roll no:");
        int roll = sc.nextInt();

        if(roll >= 0 && roll < count) {
            update(roll, name, age, course, branch, std_id, sc);
            get_details(roll, name, age, course, branch, std_id);
        }
        else {
            System.out.println("No student found");
        }
    }

    else if(choice == 3) {

        System.out.println("Search roll no:");
        int roll = sc.nextInt();

        if(roll >= 0 && roll < count) {
            get_details(roll, name, age, course, branch, std_id);
        }
        else {
            System.out.println("No student found");
        }
    }

    else if(choice == 4) {
        System.out.println("Program Exited");
        break;
    }

    else {
        System.out.println("Invalid choice");
    }
}

sc.close();

   }
    
}
    

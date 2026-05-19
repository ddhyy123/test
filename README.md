# test
练习
STU_INFO = []


def search_stu():
    search_stu_id = input("请输入想要查询的学生信息的姓名：")
    for stu_dict in STU_INFO:
        if stu_dict["name"] == search_stu_id:
            print("找到了您要查询的学生信息，信息如下")
            print("姓名：%s,电话：%s",stu_dict["name"],stu_dict["phone"])
            break
    else:
        print("不好意思，没有查询到您要查询的信息")


def modify_stu():
    stu_id = input("请输入需要修改的学生信息的序号:")
    if stu_id.isdigit():
        stu_id = int(stu_id)
    else:
        return
    if 0 <= stu_id < len(STU_INFO):
        stu_dict = STU_INFO[stu_id]
        stu_dict["name"] = input("请输入新的姓名:")
        stu_dict["phone"] = input("请输入新的电话:")


def del_menu():
    """
    删除学生信息 姓名 电话
    :return:
    """
    stu_id = input("请输入要删除的学生序号：")
    if stu_id.isdigit():
        stu_id = int(stu_id)
    else:
        return
    if 0 <= stu_id < len(STU_INFO):
        del STU_INFO[stu_id]


def add_menu():
    """
    添加学生信息 姓名 电话
    :return:
    """
    global STU_INFO
    name = input("请输入需要添加的姓名：")
    phone = input("请输入需要添加的电话：")
    new_stu_info = dict()
    new_stu_info["name"] = name
    new_stu_info["phone"] = phone
    STU_INFO.append(new_stu_info)


def print_menu():
    """
    打印菜单
    :return:
    """
    print("-" * 30)
    print("学生管理系统 V10.0")
    print("1.添加学生信息")
    print("2.删除学生信息")
    print("3.修改学生信息")
    print("4.查询学生信息")
    print("5.显示所有信息")
    print("6.退出系统")
    print("-" * 30)


def print_all_stu():
    """
    遍历所有学生信息
    :return:
    """
    i = 0
    print("序号\t\t姓名\t\t电话")
    for stu_dict in STU_INFO:
        print("%d\t\t%s\t\t%s" % (i,stu_dict["name"],stu_dict["phone"]))
        i += 1


def main():
    while True:
        print_menu()
        user_op = input("请输入对应功能的序号：")
        if user_op == "1":
            print("您选择的功能1.添加学生信息")
            add_menu()
        elif user_op == "2":
            print("您选择的功能2.删除学生信息")
            del_menu()
        elif user_op == "3":
            print("您选择的功能3.修改学生信息")
            modify_stu()
        elif user_op == "4":
            print("您选择的功能4.查询学生信息")
            search_stu()
        elif user_op == "5":
            print("您选择的功能5.显示学生信息")
            print_all_stu()
        elif user_op == "6":
            print("您选择的功能6.退出系统")
            exit_confirm = input("确定要退出吗？请输入yes or no:")
            exit_confirm = exit_confirm.lower()
            if exit_confirm == "yes":
                exit()
        else:
            print("您输入的信息有误，请重新输入")
main()

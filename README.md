# Troubleshooting-AD-Issues-CMD-Commands-PC-Offline

<h1>Summary: Lab 6 Frequent Active Directory Challenges, CMD Commands, Offline PCs</h1>

This part of my home lab documentation examines **frequent Active Directory challenges**, troubleshooting using **CMD commands**, and addressing scenarios where a **PC is offline** within a domain setting. The project offers practical solutions for tackling typical issues that administrators encounter while managing Active Directory, including authentication errors, group policy application problems, and diagnosing offline PCs.

<h2>Goals</h2>

- Recognize and address **frequent Active Directory problems**, including login difficulties and account lockouts.
- Utilize **CMD commands** to investigate and fix issues pertaining to domain connectivity, account authentication, and additional concerns.
- Manage situations where a **PC is disconnected** from the domain, which involves troubleshooting network connectivity and domain membership.
- Comprehend the process of diagnosing and resolving issues through Active Directory logs, CMD commands, and network utilities.

1. <p align="center">
   <img width="994" height="690" alt="U4ggFlk" src="https://github.com/user-attachments/assets/57482b23-a19f-4c63-b670-3370485a0eae" />
   <br />
   <br />
</p>

Currently, on our Windows Server 2022, when we attempt to ping 12.1.10.4 (local user Bob), we observe that the connection has timed out. This issue arises because the firewall associated with that account is blocking the ping request, necessitating its deactivation. To proceed, navigate to Windows Defender Firewall → Turn Windows Defender Firewall on or off.

2. <p align="center">
   <img width="793" height="594" alt="aNVsWoO" src="https://github.com/user-attachments/assets/39ab8adc-324f-485d-8cc9-89b7a359ddbf" />
   <br />
   <br />
</p>

Utilize the Helpdesk administrative credentials to enter Windows Defender Firewall, then disable all options. Subsequently, click OK to implement the changes.

3. <p align="center">
   <img width="781" height="589" alt="8672b0ac-d0ae-4515-9ad5-0d1290a0053f" src="https://github.com/user-attachments/assets/05953bc9-275b-40a1-9b85-f47d1b03ef77" />
   <br />
   <br />
</p>

Now, let's execute the command line once more on our Windows Server 2022.

4. <p align="center">
   <img width="975" height="510" alt="d84cf9dd-befa-458b-910e-8255941e2a12" src="https://github.com/user-attachments/assets/853a4c3d-11ff-47d1-9631-b8d828fcdcf9" />
   <br />
   <br />
</p>

By including the -t option in our ping command, for example, ping 12.1.10.4 -t, the command will execute continuously until it is manually terminated. This feature enables us to track network connectivity and notice any variations in packet loss over time. The ping process will cease automatically if the Desktop2 PC is powered off or restarted.

5. <p align="center">
   <img width="962" height="426" alt="ce6f8e1b-e2ae-46d8-842d-0e740de8da3f" src="https://github.com/user-attachments/assets/331a8b10-4e6d-4275-bd60-8f12546f9aa0" />
   <br />
   <br />
</p>

Next, log in as the local user Bob and open Command Prompt with administrative privileges using the Helpdesk administrative credentials. After that, enter the command gpresult /r > c:\results.txt. This command will create a group policy report for the computer and store it as a text file on the C: drive.

6. <p align="center">
   <img width="785" height="594" alt="a473c1fc-8204-4e68-b06e-890672b1c96c" src="https://github.com/user-attachments/assets/b4330431-b65d-43fb-b0d2-441fc221c6e8" />
   <br />
   <br />
</p>



7. <p align="center">
   <img width="753" height="511" alt="4KKfwe8" src="https://github.com/user-attachments/assets/3b4d5494-f56f-4485-b2e9-11f34e57e7b9" />
   <br />
   <br />
</p>

If we do not execute it with administrative privileges, the command line will restrict our access.

8. <p align="center">
   <img width="963" height="501" alt="5dcf3b08-997e-41b8-8064-8e6c4929d1b7" src="https://github.com/user-attachments/assets/4960b79b-1888-479f-aaea-f291bbe29e12" />
   <br />
   <br />
</p>

Additional command lines like gpupdate /help can offer a list of options available for the gpupdate command.

9. <p align="center">
   <img width="959" height="725" alt="zJS7MCR" src="https://github.com/user-attachments/assets/713e9df9-663d-44b7-9232-f758b7b861d9" />
   <br />
   <br />
</p>

Gpresult /? will show a list of options that are available for the command.

10. <p align="center">
   <img width="958" height="694" alt="zrCli4m" src="https://github.com/user-attachments/assets/775520cd-7716-453e-8f0c-2a55a1bd5506" />
   <br />
   <br />
</p>

Gpresult /r shows the Group Policy results for the current user and computer.

11. <p align="center">
   <img width="954" height="693" alt="lfb2uEO" src="https://github.com/user-attachments/assets/88748778-a773-4aa9-9b2f-a1d3602d3916" />
   <br />
   <br />
</p>

Next, we will examine several typical challenges that Helpdesk teams might face while supporting users, including situations where a user account gets locked out. To demonstrate this, we will log out of Bob's account and intentionally lock it by entering the wrong password.

12. <p align="center">
   <img width="1021" height="762" alt="a84e918e-999f-4b15-84bd-9a8286430a74" src="https://github.com/user-attachments/assets/092f11ec-7f60-4d5f-800f-74d6a2120c43" />
   <br />
   <br />
</p>

In this situation, when a user is unable to access their account and reaches out to the helpdesk or administrators for assistance, the usual procedure involves accessing Active Directory Users and Computers. From there, they would search for the user and unlock the account. Let's demonstrate this process using our Helpdesk account. Begin by opening Active Directory Users and Computers, then right-click on the domain SimoTech.com and search for Bob, ensuring that the entire directory is selected. After locating Bob, double-click on his name, navigate to the 'Account' tab, and then choose 'Unlock Account'. Finally, click 'Apply' and then 'OK'. Bob can now successfully log into his account.

13. <p align="center">
   <img width="593" height="576" alt="PePNeEH" src="https://github.com/user-attachments/assets/23db1b09-c3e4-4329-a71b-1265afdb6f39" />
   <br />
   <br />
</p>

Bob can now log in once his account has been unlocked.

14. <p align="center">
   <img width="401" height="530" alt="AUzuqdi" src="https://github.com/user-attachments/assets/b05ceedf-e127-4854-8d5a-b906c46adf1a" />
   <br />
   <br />
</p>

Now, let's make a scenario in which Bob's account has been disabled for an unspecified reason and he has forgotten his password. We will deliberately disable Bob's account by selecting it again in Active Directory Users and Computers on the Helpdesk machine.

15. <p align="center">
   <img width="748" height="527" alt="Gez9w8c" src="https://github.com/user-attachments/assets/651b1239-c66f-4aa4-bc17-954de83f532e" />
   <br />
   <br />
</p>

Let's consider a situation in which Bob's account has been disabled for some reason, and he cannot recall his password. As a helpdesk, we can locate Bob's user profile in Active Directory Users and Computers by utilizing the Find command on the domain → selecting Entire Directory and searching for Bob → right-clicking on his name and choosing Enable Account.

16. <p align="center">
   <img width="1016" height="766" alt="f8a7e1e5-cec2-4de9-bbf7-03d71de3f802" src="https://github.com/user-attachments/assets/faa96e45-8a37-4195-b897-b6a30a34ebcf" />
   <br />
   <br />
</p>



17. <p align="center">
   <img width="749" height="532" alt="b3841479-47a2-458e-8dc5-f1cf6f1dec48" src="https://github.com/user-attachments/assets/b235c4e1-0c77-4b14-a815-6e3819681714" />
   <br />
   <br />
</p>

As Bob has forgotten his password, we can issue him a temporary password that will enable him to log in and subsequently change it to his personal password during his next login. To accomplish this, right-click on Bob and choose Reset Password. Make sure that the option for User must change password at next logon is activated.

18. <p align="center">
   <img width="751" height="525" alt="mqic3vq" src="https://github.com/user-attachments/assets/64bb204b-1a6e-4f60-9541-6dc8153385b5" />
   <br />
   <br />
</p>



19. <p align="center">
   <img width="1028" height="760" alt="fa00c53f-0ec6-4e80-a676-7cd7a955c285" src="https://github.com/user-attachments/assets/35643edc-dc4b-4e63-949b-0024d5da52d6" />
   <br />
   <br />
</p>



20. <p align="center">
   <img width="1025" height="769" alt="d5ed5cfc-c1e4-4dd7-a1bb-559d726a0993" src="https://github.com/user-attachments/assets/39e17b30-24d5-4926-bf4e-488ccbbec7bf" />
   <br />
   <br />
</p>

Now, let’s set up a situation in which **Bob’s** account becomes inactive either due to a lack of activity or because an administrator has designated an expiration date for the account. To accomplish this:

1. Choose **Bob** in **Active Directory Users and Computers**.
2. Navigate to the **Account** tab.
3. In the **Account expires** section, select **End of** and pick a date that has already elapsed.

21. <p align="center">
   <img width="394" height="223" alt="9ywsSvZ" src="https://github.com/user-attachments/assets/05acb640-540d-43c7-a964-9b28ff2116da" />
   <br />
   <br />
   

   22. <p align="center">
   <img width="1018" height="760" alt="37baf75e-5cb5-464a-a2bd-2b141c498ad6" src="https://github.com/user-attachments/assets/1a819e2c-9e5d-4fd5-8268-bd161005c43e" />
   <br />
   <br />
</p>

To address this issue, the Helpdesk account must navigate to Active Directory Users and Computers → utilize the Find function in the domain to search for Bob → choose Entire Directory → access Bob’s account → proceed to the Account tab, and then select Never under Account expires.

23. <p align="center">
   <img width="389" height="221" alt="kAbtOvL" src="https://github.com/user-attachments/assets/4393ca11-779b-4637-a46a-735208a5d052" />
   <br />
   <br />
</p>
</p>

To ensure that Bob's account is valid, launch Command Prompt from the Helpdesk account and enter net user Bob /domain. This command will confirm that the account is active, enabling Bob to log in.

24. <p align="center">
   <img width="957" height="521" alt="30d2977e-1e50-4369-80fa-7403f1288032" src="https://github.com/user-attachments/assets/8243056b-a53b-4272-afb8-120446b47607" />
   <br />
   <br />
</p>

Let's make a situation where the computer is no longer part of the domain. In the Helpdesk account within Active Directory Users and Computers, navigate to Computers, right-click on the computer, and choose Disable Account.

25. <p align="center">
   <img width="747" height="523" alt="c1db907a-b934-4f48-bf44-fd7353ebcf06" src="https://github.com/user-attachments/assets/75a78926-4011-4279-ba85-5282cad74d33" />
   <br />
   <br />
</p>

Let's utilize our Helpdesk account to log into desktop2. It is expected to generate an error.

26. <p align="center">
   <img width="1024" height="768" alt="89463c39-3a99-4cb2-9db2-92c4b935e253" src="https://github.com/user-attachments/assets/602e7af6-0ead-4781-af15-d3b744210e94" />
   <br />
   <br />
</p>

If a computer has been removed from a domain, we can often resolve the issue by accessing Active Directory Users and Computers, selecting the affected computer (Desktop2), and enabling it. We are now able to log back into our accounts

27. <p align="center">
   <img width="750" height="529" alt="Kvok1dm" src="https://github.com/user-attachments/assets/3f1e3798-993d-4c4f-8d62-210c7decfb67" />
   <br />
   <br />
</p>

Now, let's explore an alternative method to remove the computer from the domain. We will proceed to delete **Desktop2** from the domain. In **Active Directory Users and Computers**, under the **Helpdesk** account, select **Computers**, then right-click and choose to delete **Desktop2**.

Next, we will create a new user: navigate to **Users**, right-click, and select **New** → **User**. Enter the **First/Last Name** and set the **User logon** as **Test**, then click **Finish**.

Finally, try logging into **Desktop2** with the **Test** account. An error message should appear, indicating that the computer is no longer associated with the domain.

28. <p align="center">
   <img width="1023" height="767" alt="75f3a6ce-064d-472e-87b2-eee70e2e4086" src="https://github.com/user-attachments/assets/2ebc6e21-4025-44b1-9478-da6ac311b274" />
   <br />
   <br />
</p>

To reintegrate Desktop2 into our Computers domain, we must log in as an administrator. To accomplish this, type “.\administrator” and input your password.

29. <p align="center">
   <img width="1024" height="761" alt="qkq7etv" src="https://github.com/user-attachments/assets/6a81fd36-b27b-415b-8edf-fcb52361fb89" />
   <br />
   <br />
</p>

Next, open File Explorer → right-click on This PC → choose Properties → click on Rename this PC (Advanced) → select Change → under Member of, modify it to Workgroup. After that, restart the computer.

30. <p align="center">
   <img width="320" height="388" alt="ScBN8SQ" src="https://github.com/user-attachments/assets/52d5495a-3e91-4a8f-b8c6-1c7748e01847" />
   <br />
   <br />
</p>

Log in as **Administrator** and repeat the steps to re-add the computer to the domain. Navigate to **File Explorer** → right-click on **This PC** → choose **Properties** → click on **Rename this PC (Advanced)** → select **Change**, and then re-add it to the domain as **RedForce.com**. After that, proceed with a restart.

Next, return to the **Helpdesk** account in **Active Directory Users and Computers**, and under **Computers**, you should find that **Desktop2** has been successfully re-added to the domain.

31. <p align="center">
   <img width="750" height="526" alt="YU5Iwp5" src="https://github.com/user-attachments/assets/bb7299a3-bf42-4bcb-bc77-85d2c42b4a8b" />
   <br />
   <br />
</p>

Congratulations! We have successfully addressed several common Active Directory issues, utilized CMD commands effectively, and resolved PC offline scenarios. 

There is an alternative way to let user enters a text prior to do next steps is parameterized. However, the textbox ( or other controls) always is visible is not a good choice.
The following code snippet show how to do it with a Popup window Param action.


`



        private void Action_CustomizePopupWindowParams(object sender, CustomizePopupWindowParamsEventArgs e)
        {
            var os = Application.CreateObjectSpace(typeof(SimpleInfo));
            var simpleInfoObject = os.CreateObject<SimpleInfo>();
            e.SetDetailView(os, simpleInfoObject);
            e.DialogController.SaveOnAccept = false;
        }

        private void Action_Huy_Execute(object sender, PopupWindowShowActionExecuteEventArgs e)
        {
            var simpleInfo = e.PopupWindowViewCurrentObject as SimpleInfo;
            doSomeThing(simpleInfo.Message);
            ...
            ObjectSpace.CommitChanges();
            View.ReloadAndRefresh();
        } 
`

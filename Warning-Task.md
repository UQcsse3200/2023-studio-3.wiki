# Description
The WarningTask is ran for 3 seconds to allow the WarningComponent to display an incoming mob warning.
# Functionality
The starting time is stored in a ```long startTime``` variable. With every update, the task updates the owner's ```WarningComponent```, checks for the 3 seconds limit, and exits along with the component using the following methodology:
`@Override
    public void update() {
        owner.getEntity().getComponent(WarningComponent.class).update();
        if (ServiceLocator.getTimeSource().getTime() > startTime + 3000) {
            owner.getEntity().dispose();
        }
    }`
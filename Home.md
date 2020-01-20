1.二叉树树创建与求深度
public class Test1 {

    public static class TreeNode {
        int val = 0;
        TreeNode left = null;
        TreeNode right = null;
        public TreeNode(int val) {
            this.val = val;
        }
    }
   
    private static int TreeDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }
        int left = TreeDepth(root.left);
        int right = TreeDepth(root.right);
        int depth = left > right ? left + 1 : right + 1;
        System.out.println("depth:" + depth+"val: "+root.val+"left: "+left+"right: "+right);
        return depth;
    }

    private static TreeNode createBinaryTree(int[] array, int index) {
        TreeNode treeNode = null;
        if(index < array.length){
            treeNode = new TreeNode(array[index]);
            treeNode.left = createBinaryTree(array,2*index+1);
            treeNode.right = createBinaryTree(array,2*index+2);
        }
        return treeNode;
    }

    public static void main(String[] args) {
        int[] array = {1, 2, 3, 4, 5, -1, 6, -1, -1, 7};
        TreeNode root = createBinaryTree( array, 0);
        TreeDepth(root);
    }

}


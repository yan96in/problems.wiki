private void changeAvatar() {
        Intent intent=new Intent();
        intent.setType("image/*");
        intent.setAction(Intent.ACTION_GET_CONTENT);
        startActivityForResult(intent,1);
    }
    @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        switch (resultCode) {
            case -1:
                Uri uri=data.getData();
                ContentResolver cr=getContext().getContentResolver();
                Bitmap bitmap= null;
                try {
                    bitmap = BitmapFactory.decodeStream(cr.openInputStream(uri));
                } catch (FileNotFoundException e) {
                    e.printStackTrace();
                }
//这里选择了先转换成drawable再更换，也可以直接用setImageBitmap直接更换
                Drawable drawable=new BitmapDrawable(bitmap);
                ((CircleImageView)v.findViewById(R.id.avatar)).setImageDrawable(drawable);
                break;
            default:
                break;
        }
    }
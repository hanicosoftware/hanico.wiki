Problem : 

TypeScript getting error TS2304: cannot find 'h' / Cannot use JSX unless the '--jsx' flag is provided

Solution : 

create-react-app is broken out of the box. AS OF 2021 APRIL

Inside of tsconfig, include was set only to /src, Change to:

  "include": [
    "./src/**/*.ts"
  ]
source : https://stackoverflow.com/questions/50432556/cannot-use-jsx-unless-the-jsx-flag-is-provided
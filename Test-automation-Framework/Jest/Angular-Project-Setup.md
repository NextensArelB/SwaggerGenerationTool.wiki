Create angular application
`npx ng new jest-example --directory ./ --routing --style=scss`

Remove redundant packages
`npm rm karma karma-chrome-launcher karma-coverage karma-jasmine karma-jasmine-html-reporter jasmine-core @types/jasmine`

Install jest
`npm i -D jest @types/jest jest-preset-angular ts-node`

Initialize jest
`npx jest --init`
> √ Would you like to use Jest when running "test" script in "package.json"? ... yes
> √ Would you like to use Typescript for the configuration file? ... yes
> √ Choose the test environment that will be used for testing » jsdom (browser-like)
> √ Do you want Jest to add coverage reports? ... yes
> √ Which provider should be used to instrument code for coverage? » babel
> √ Automatically clear mock calls, instances and results before every test? ... no

Edit `rootDir/jest.config.ts`
``` ts
export default {
  preset: 'jest-preset-angular'
  setupFilesAfterEnv: ['<rootDir>/setup-jest.ts'],
  globals: {
    'ts-jest': {
      tsconfig: '<rootDir>/tsconfig.spec.json',
    },
  },
}
```

Edit `rootDir/setup-jest.ts`
``` ts
import 'jest-preset-angular/setup-jest';
```

Edit `rootDir/tsconfig.spec.json`
``` json
{
  "compilerOptions": {
    "esModuleInterop": true,
    "types": ["jest"]
  },
  "files": ["src/polyfills.ts"],
}
```

Delete files
- `rootDir/src/test.ts`
- `rootDir/karma.config.js`

Run tests
`npm run test`
2. ActionCreators(calculatorActions.spec.js)
We just try to assert that the actionCreators return the action that we expect.
import {addInputs,subtractInputs} from '../src/js/actions/calculatorActions'
describe('>>>A C T I O N --- Test calculatorActions',()=>{
    it('+++ actionCreator addInputs', () => {
        const add = addInputs(50)
        expect(add).toEqual({type:"ADD_INPUTS",output:50})
    });
it('+++ actionCreator subtractInputs', () => {
        const subtract = subtractInputs(-50)
        expect(subtract).toEqual({type:"SUBTRACT_INPUTS",output:-50})
    });
});
3. Reducers(calculatorReducers.spec.js)
Just like actionCreator, we assert reducer.
import calculatorReducers from '../src/js/reducers/calculatorReducers'
describe('>>>R E D U C E R --- Test calculatorReducers',()=>{
    it('+++ reducer for ADD_INPUT', () => {
        let state = {output:100}
        state = calculatorReducers(state,{type:"ADD_INPUTS",output:500})
        expect(state).toEqual({output:500})
    });
    it('+++ reducer for SUBTRACT_INPUT', () => {
        let state = {output:100}
        state = calculatorReducers(state,{type:"SUBTRACT_INPUTS",output:50})
        expect(state).toEqual({output:50})
    });
});
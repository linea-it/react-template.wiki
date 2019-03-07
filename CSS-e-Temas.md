- Estilos globais de aplicações devem ficar em [/src/theme/MaterialTheme.js](https://github.com/linea-it/react-template/blob/master/src/theme/MaterialTheme.js)
- Caso existe a necessidade de criação de um estilo específico que não será mais utilizado utilizar o padrão inline

e.g.:

```javascript
import React from 'react';
import Proptypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';

const styles = {
  textBig: {
    fontSize: '10vw',
  },
};

class Inline extends React.Component {
  static propTypes = {
    classes: Proptypes.object.isRequired,
  };

  render() {
    const { classes } = this.props;
    return <div className={classes.textBig}>TEST</div>;
  }
}

export default withStyles(styles)(Inline);
```
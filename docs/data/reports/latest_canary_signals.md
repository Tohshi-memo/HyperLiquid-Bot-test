# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T18:22:25.472204+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.14` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0099` n `13`; crypto_alt avg `0.2462` n `240`; crypto_major avg `0.3013` n `8`; equity avg `0.033` n `212`; fx avg `-0.0062` n `6`; index avg `0.0022` n `27`; metal avg `0.0027` n `21`; unknown avg `0.543` n `1528`
- 1h: commodity avg `-0.1019` n `13`; crypto_alt avg `1.0135` n `240`; crypto_major avg `1.0534` n `8`; equity avg `0.2215` n `212`; fx avg `-0.0019` n `6`; index avg `0.0212` n `27`; metal avg `0.0165` n `21`; unknown avg `3.4422` n `1462`
- 4h: commodity avg `-0.4279` n `13`; crypto_alt avg `1.2229` n `240`; crypto_major avg `1.4528` n `8`; equity avg `0.1898` n `212`; fx avg `0.0025` n `6`; index avg `0.0005` n `27`; metal avg `-0.0038` n `21`; unknown avg `9.0617` n `1440`
- 24h: commodity avg `2.3516` n `13`; crypto_alt avg `-4.1331` n `240`; crypto_major avg `-3.5684` n `8`; equity avg `-2.1902` n `212`; fx avg `-0.0605` n `6`; index avg `-0.3233` n `27`; metal avg `-0.2067` n `21`; unknown avg `165.413` n `999`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2229`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1743`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1498`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1372`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1369`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1274`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1229`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1005`, n `668`, weak_sample_signal

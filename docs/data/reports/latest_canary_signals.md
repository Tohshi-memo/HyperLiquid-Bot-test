# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T01:51:36.920194+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0315` n `13`; crypto_alt avg `-0.0582` n `240`; crypto_major avg `-0.0385` n `8`; equity avg `0.005` n `196`; fx avg `0.02` n `6`; index avg `0.0086` n `27`; metal avg `0.0661` n `21`; unknown avg `0.3782` n `1370`
- 1h: commodity avg `0.028` n `13`; crypto_alt avg `0.2284` n `240`; crypto_major avg `0.2161` n `8`; equity avg `0.1617` n `196`; fx avg `0.0303` n `6`; index avg `0.0325` n `27`; metal avg `0.089` n `21`; unknown avg `-0.0367` n `1350`
- 4h: commodity avg `-0.0462` n `13`; crypto_alt avg `0.4399` n `240`; crypto_major avg `0.5237` n `8`; equity avg `-0.2446` n `196`; fx avg `0.0049` n `6`; index avg `-0.0404` n `27`; metal avg `-0.0166` n `21`; unknown avg `187.0683` n `1328`
- 24h: commodity avg `-0.7015` n `13`; crypto_alt avg `1.0619` n `240`; crypto_major avg `0.5757` n `8`; equity avg `1.7107` n `196`; fx avg `-0.0654` n `6`; index avg `0.163` n `27`; metal avg `0.3269` n `21`; unknown avg `2.5002` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1381`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal

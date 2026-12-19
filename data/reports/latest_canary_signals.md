# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T08:42:42.091842+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0151` n `13`; crypto_alt avg `0.1178` n `240`; crypto_major avg `-0.02` n `8`; equity avg `-0.0377` n `170`; fx avg `-0.0039` n `6`; index avg `-0.0037` n `27`; metal avg `0.0024` n `21`; unknown avg `0.0648` n `1278`
- 1h: commodity avg `0.0257` n `13`; crypto_alt avg `0.3754` n `240`; crypto_major avg `0.3418` n `8`; equity avg `-0.0196` n `170`; fx avg `-0.0133` n `6`; index avg `-0.0001` n `27`; metal avg `0.0178` n `21`; unknown avg `1.5523` n `1222`
- 4h: commodity avg `-0.0301` n `13`; crypto_alt avg `0.6868` n `240`; crypto_major avg `0.7872` n `8`; equity avg `0.0959` n `170`; fx avg `-0.0173` n `6`; index avg `0.0081` n `27`; metal avg `0.0217` n `21`; unknown avg `0.8007` n `1202`
- 24h: commodity avg `0.0768` n `13`; crypto_alt avg `4.3777` n `240`; crypto_major avg `6.3196` n `8`; equity avg `3.4082` n `170`; fx avg `-0.0273` n `6`; index avg `0.2602` n `27`; metal avg `0.1666` n `21`; unknown avg `206.8327` n `993`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal

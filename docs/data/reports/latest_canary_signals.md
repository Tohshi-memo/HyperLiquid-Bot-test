# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T08:37:44.028345+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0419` n `13`; crypto_alt avg `0.1246` n `240`; crypto_major avg `0.1063` n `8`; equity avg `-0.0766` n `188`; fx avg `0.0191` n `6`; index avg `-0.01` n `27`; metal avg `0.0074` n `21`; unknown avg `0.1686` n `1364`
- 1h: commodity avg `0.0007` n `13`; crypto_alt avg `0.3449` n `240`; crypto_major avg `0.2709` n `8`; equity avg `-0.202` n `188`; fx avg `-0.0102` n `6`; index avg `-0.0214` n `27`; metal avg `0.0023` n `21`; unknown avg `1.5241` n `1312`
- 4h: commodity avg `-0.237` n `13`; crypto_alt avg `0.3727` n `240`; crypto_major avg `0.1573` n `8`; equity avg `0.2612` n `188`; fx avg `0.0257` n `6`; index avg `0.0267` n `27`; metal avg `0.1375` n `21`; unknown avg `1.6925` n `1276`
- 24h: commodity avg `-0.1754` n `13`; crypto_alt avg `1.6309` n `240`; crypto_major avg `2.957` n `8`; equity avg `-0.3137` n `188`; fx avg `-0.0327` n `6`; index avg `0.0204` n `27`; metal avg `0.0244` n `21`; unknown avg `3.7611` n `1016`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1557`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1011`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.067`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0621`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.057`, n `668`, weak_sample_signal

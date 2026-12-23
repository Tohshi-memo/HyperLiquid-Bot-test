# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T03:07:26.156561+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.8855` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.8335` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.7878` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.71` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-1.8378` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0304` n `13`; crypto_alt avg `0.1594` n `240`; crypto_major avg `0.1619` n `8`; equity avg `-0.1665` n `188`; fx avg `0.0102` n `6`; index avg `-0.0227` n `27`; metal avg `-0.0235` n `21`; unknown avg `0.0991` n `1352`
- 1h: commodity avg `0.0587` n `13`; crypto_alt avg `-0.0535` n `240`; crypto_major avg `0.3801` n `8`; equity avg `-0.0506` n `188`; fx avg `-0.0233` n `6`; index avg `-0.0174` n `27`; metal avg `-0.0327` n `21`; unknown avg `-0.0992` n `1352`
- 4h: commodity avg `-0.1138` n `13`; crypto_alt avg `-2.3183` n `240`; crypto_major avg `-2.9016` n `8`; equity avg `-1.0638` n `188`; fx avg `-0.0045` n `6`; index avg `-0.0681` n `27`; metal avg `-0.0161` n `21`; unknown avg `0.3625` n `1340`
- 24h: commodity avg `0.5885` n `13`; crypto_alt avg `0.6035` n `240`; crypto_major avg `1.8531` n `8`; equity avg `-2.579` n `188`; fx avg `0.0409` n `6`; index avg `-0.1867` n `27`; metal avg `-0.1098` n `21`; unknown avg `3.737` n `1022`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0559`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0531`, n `668`, weak_sample_signal

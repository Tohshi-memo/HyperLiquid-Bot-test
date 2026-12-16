# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T18:07:33.816232+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.0331` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.913` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.6352` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0222` n `13`; crypto_alt avg `0.1712` n `240`; crypto_major avg `-0.1506` n `8`; equity avg `-0.1045` n `170`; fx avg `0.0037` n `6`; index avg `-0.0134` n `27`; metal avg `-0.0865` n `21`; unknown avg `0.573` n `1266`
- 1h: commodity avg `0.0446` n `13`; crypto_alt avg `-0.2262` n `240`; crypto_major avg `-0.3405` n `8`; equity avg `-0.0376` n `170`; fx avg `-0.0158` n `6`; index avg `0.008` n `27`; metal avg `-0.086` n `21`; unknown avg `2.0687` n `1266`
- 4h: commodity avg `0.1107` n `13`; crypto_alt avg `-1.5388` n `240`; crypto_major avg `-1.9224` n `8`; equity avg `-0.6567` n `170`; fx avg `-0.0241` n `6`; index avg `-0.0094` n `27`; metal avg `-0.2872` n `21`; unknown avg `-0.4884` n `1252`
- 24h: commodity avg `0.8246` n `13`; crypto_alt avg `-2.1008` n `240`; crypto_major avg `-4.8023` n `8`; equity avg `-0.2493` n `170`; fx avg `-0.056` n `6`; index avg `-0.0362` n `27`; metal avg `-0.905` n `21`; unknown avg `1.4837` n `1147`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1944`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1887`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0607`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.056`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0543`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0475`, n `668`, weak_sample_signal
